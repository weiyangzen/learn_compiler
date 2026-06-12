# Research: sources/cargo/src/cargo/ops/cargo_test.rs

## Purpose
Implements `cargo test` and `cargo bench` execution after compilation, including unit tests, integration tests, doctests, `--no-run`, and `--no-fail-fast` behavior.

## Important APIs/Data Structures
- `TestOptions` bundles compile options and execution flags.
- `TestKind` distinguishes tests, benches, and doctests because `Unit` alone does not.
- `UnitTestError` records a failed unit and can reconstruct rerun CLI flags.
- Core helpers: `run_tests`, `run_benches`, `compile_tests`, `run_unit_tests`, `run_doc_tests`, `cmd_builds`, `no_fail_fast_err`, `report_test_error`.

## Control Flow
Both `run_tests` and `run_benches` start with `compile_tests`, which calls `ops::compile` and sorts the produced test units. In `--no-run` mode, they only print executable descriptions. Otherwise `run_tests` executes compiled test binaries and then doctests, while `run_benches` appends `--bench` and executes only benchmark binaries.

`run_unit_tests` builds one `ProcessBuilder` per compiled test output, emits concise or verbose run lines, executes the child, and either records the failure or short-circuits with a `CliError` depending on `no_fail_fast`. `run_doc_tests` constructs a custom rustdoc invocation with color, target, linker, runner, panic-strategy, native library, lint, unstable-option, and forwarded test-arg handling. Shared helpers format executable descriptions, derive exit codes from `ProcessError`, aggregate deferred failures, and print rerun hints.

## Dependencies
- Compile subsystem: `Compilation`, `Unit`, `UnitOutput`, `Doctest`, `ops::compile`.
- Process helpers: `ProcessBuilder`, `ProcessError`.
- Cargo CLI/reporting types: `CliError`, `CliResult`, `GlobalContext`, verbosity and color settings.
- Target/profile model: `TargetKind`, `PanicStrategy`.

## Integration Points
- Sits directly on top of generic compilation and target-runner configuration.
- Uses `compilation.target_process` and `compilation.rustdoc_process` to preserve runner/wrapper behavior from the build layer.
- Emits rerun flags that users can paste back into Cargo for targeted retries.

## Risks
- Test execution semantics differ by harness, doctest, and bench mode, so small changes in argument plumbing can create subtle regressions.
- `--no-fail-fast` intentionally normalizes final failure to Cargo exit code `101`, which differs from single-process passthrough behavior.
- Doctest setup is dense: linker, runner, panic strategy, native dirs, and `--test-args` must stay aligned with rustdoc expectations.

## Test/Build Signals
Successful compilation is necessary but not sufficient; runtime process exit codes determine final success. `--no-run` provides a build-only signal, while `report_test_error` adds rerun guidance and `--no-capture` hints when executed tests fail abnormally.
