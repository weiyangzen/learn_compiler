# Research: sources/cargo/src/cargo/util/workspace.rs

## Purpose
This module contains workspace-oriented CLI helpers. It prints user-facing lists of selectable packages or targets when options like `--bin` or `--example` need an argument, and it computes stable source-path/cwd pairs for compiler invocation so moving around a workspace does not unnecessarily perturb build inputs.

## Important APIs/Data Structures
- `print_available_packages(ws)`, `print_available_examples`, `print_available_binaries`, `print_available_benches`, `print_available_tests`: option-guidance helpers that terminate with formatted errors.
- `path_args(ws, unit) -> (PathBuf, PathBuf)`: computes the path passed to `rustc`/`rustdoc` plus the working directory to use.
- `add_path_args(ws, unit, cmd)`: appends the computed path and cwd onto a `ProcessBuilder`.
- Internal helpers `get_available_targets` and `print_available_targets`.

## Control Flow
The printing helpers all follow the same pattern. They resolve package selection from `CompileOptions::spec`, collect matching targets filtered by predicates like `Target::is_bin` or `Target::is_example`, sort them deterministically, format an explanatory message, embed shell hyperlink output for each source path or manifest path, and then `bail!` with the formatted string so the caller surfaces it as an error/help message.

`path_args` handles the more subtle build-path logic. It starts from the target's source path, substituting the metabuild path when necessary. For path-based packages it tries to relativize the source path against the workspace root, or against an alternate root specified by unstable CLI state (`-Z root-dir`). If relativization succeeds it returns the relative source path plus that root as cwd; otherwise it falls back to using the absolute source path and the package root as cwd. `add_path_args` simply applies that pair to a subprocess builder.

## Dependencies
- Cargo core types: `Workspace`, `Target`, `Unit`, `TargetSourcePath`.
- Compile selection via `crate::ops::CompileOptions`.
- Process/path utilities: `cargo_util::ProcessBuilder`, `cargo_util::paths::normalize_path`.
- Error handling: `anyhow::bail`, `CargoResult`.

## Integration Points
- Used by CLI command implementations that need to explain valid package/target argument values.
- The path computation directly influences compiler command lines, affecting diagnostics, debug info, and cache behavior.
- Shell hyperlink generation ties this module into Cargo's terminal UX layer through `ws.gctx().shell()`.

## Risks
- `path_args` is cache-sensitive infrastructure. Changing how it relativizes paths can trigger rebuilds, alter debug info, or degrade error-message readability.
- The "print and bail" design assumes callers surface the generated text appropriately; misuse could turn guidance into opaque failures.
- Hyperlink output depends on shell capabilities and correct source paths. Broken path selection would degrade both UX and compiler behavior.

## Test/Build Signals
- The long doc comment above `path_args` documents explicit invariants around reproducibility and cwd independence, signaling that this function is part of Cargo's incremental-build stability contract.
- There are no inline tests in this file, so confidence comes from command-level and build-behavior integration tests.
- Sorting of available targets before printing is an observable determinism signal for CLI output.
