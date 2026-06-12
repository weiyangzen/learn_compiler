# Research: sources/cargo/src/cargo/ops/cargo_run.rs

## Purpose
Implements `cargo run`: validate executable target selection, compile the chosen target, and replace the current Cargo process with the built executable.

## Important APIs/Data Structures
- `run` is the only public function.
- Uses `CompileOptions`, `UnitOutput`, `TargetKind`, `MaybePackage`, and `Workspace`.

## Control Flow
The function first rejects glob-based target filters because `cargo run` must select at most one executable. It computes candidate runnable targets from the packages selected by `CompileOptions`, using the filter only for diagnostics. It then rejects empty selections, example-library selections, or multi-target ambiguity, and enforces at most one `--target` kind through `single_requested_kind`.

After validation it calls `ops::compile`, extracts the single produced binary from `compile.binaries`, builds a `ProcessBuilder` through `compile.target_process`, applies an embedded-manifest `arg0` override when relevant, resets the child working directory to the caller’s current directory, appends user arguments, optionally displays env vars in extra-verbose mode, prints a `Running` status, and ends with `exec_replace`.

## Dependencies
- Cargo compile pipeline: `ops::compile`, `CompileOptions`, `UnitOutput`.
- Package/target model: `TargetKind`, `MaybePackage`, `Workspace`.
- Standard process/path formatting helpers.

## Integration Points
- Delegates almost all compilation logic to the generic compile subsystem.
- Relies on `compile.target_process` for runner/wrapper configuration, then only adjusts cwd and arguments for `cargo run` semantics.
- Replaces the Cargo process instead of spawning-and-waiting, so exit behavior matches the target binary directly.

## Risks
- The pre-compile target scan is diagnostic-only; the final compile result still decides what binary exists, so drift between the two selection paths would be user-visible.
- Embedded-package handling changes `arg0`, which is subtle and only relevant to specialized package types.
- Multi-binary workspaces are intentionally strict and require either `--bin` or `default-run`.

## Test/Build Signals
Success requires exactly one compiled executable in `compile.binaries`. Failure modes are explicit and front-loaded: unsupported glob filters, no runnable bin, library examples, multiple candidate executables, or multiple target kinds.
