# agent-core-sdk

Shared MoonBit process infrastructure (`totto2727/agent-core-sdk/cli`) for invoking JSONL-emitting agent CLIs.

## Scope and rules

- `src/cli` owns process invocation, stdin delivery, ordered JSONL decoding, stderr capture, callback-requested stop, and cancellation-safe cleanup; provider-specific arguments, events, and turn aggregation belong in provider SDKs.
- `src/server` is reserved for future server infrastructure; do not add server behavior to `src/cli`.
- Formal CLI process lifecycle contract lives in `specs/cli-session-lifecycle.fsl`.
- Preferred target is `wasm`, secondary target is `native` (`+wasm+native` in `moon.mod`); keep source target-neutral.
- Keep root `README.mbt.md` as the physical module overview with `README.md -> README.mbt.md`, and `src/cli/README.mbt.md` as the physical package guide.
- Keep test-only imports in `src/cli/moon.pkg` under `for "test"`, document public symbols with `///` comments, and do not create `CLAUDE.md`.

## Commands

Run from the repository root inside `nix develop`:

- `moon check` / `moon test` / `moon build` — Check, test, and build the preferred `wasm` target.
- `moon check --target native` / `moon test --target native` — Validate the `native` target.
- `(cd src/cli && moon check && moon test)` — Validate the `cli` package and its checked `README.mbt.md`.
- `moon info` — Regenerate package interface metadata after public API changes.
- `moon package --list` — Confirm published package files.
