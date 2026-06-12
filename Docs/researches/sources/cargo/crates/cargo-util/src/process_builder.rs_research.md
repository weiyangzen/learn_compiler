# Research: sources/cargo/crates/cargo-util/src/process_builder.rs

## Purpose
`ProcessBuilder` is Cargo's higher-level wrapper around `std::process::Command`. It centralizes command construction, environment shaping, wrapper chaining, stdin injection, argfile fallback for oversized command lines, and multiple execution modes (`status`, `output`, streaming, and exec-replace).

## Important APIs/data structures
- `ProcessBuilder`: stores `program`, optional `arg0`, `args`, explicit `env` overrides, `cwd`, wrapper stack, optional `jobserver::Client`, display/argfile flags, and optional `stdin` bytes.
- Builder mutators: `program`, `arg0`, `arg`, `args`, `args_replace`, `cwd`, `env`, `env_remove`, `inherit_jobserver`, `display_env_vars`, `retry_with_argfile`, `stdin`, `wrapped`.
- Execution APIs: `status`, `exec`, `exec_replace`, `output`, `exec_with_output`, `exec_with_streaming`, `build_command`.
- Internal helpers: `build_command_without_args`, `build_command_with_argfile`, `should_retry_with_argfile`, `piped`, `debug_force_argfile`, platform `imp::exec_replace`, and `imp::command_line_too_big`.

## Control flow
- Normal execution path builds a `Command`, spawns it, optionally writes buffered stdin, then waits for status or collected output.
- If spawn fails with platform-specific "command line too big" and `retry_with_argfile` is enabled, control switches to `build_command_with_argfile`, which writes arguments to a temp file and passes `@path` to the subprocess.
- `exec_with_streaming` pipes stdout/stderr, uses `read2` to multiplex both streams, emits complete lines to callbacks, optionally captures the same bytes into an `Output`, and converts callback failures or non-zero exits into `ProcessError`.
- Unix `exec_replace` uses `CommandExt::exec`, retrying with an argfile if needed; Windows emulates replacement by installing a Ctrl-C handler and calling `exec`.

## Dependencies
- Internal: `crate::process_error::ProcessError`, `crate::read2`.
- External crates: `anyhow`, `jobserver`, `shell_escape`, `tempfile`, `tracing`.
- Std/process APIs: `std::process::{Command, Output, ExitStatus, Stdio}`, OS-specific `CommandExt`.

## Integration points
- Used anywhere Cargo needs reproducible subprocess launching with consistent diagnostics.
- Jobserver propagation ties build parallelism into child tools like `make` or compilers.
- Argfile fallback is tailored to `rustc`/`rustdoc` command families that support `@path` syntax.
- `fmt::Display` output is designed for user-facing error messages and logs.

## Risks
- Argfile mode only supports UTF-8 arguments without newlines; incompatible flags fail before launch.
- Streaming mode line parsing only emits complete newline-terminated segments until EOF; odd output framing can change callback timing.
- Wrapper handling in `args_replace` is subtle: replacing args also rewrites wrapper state.
- `exec_replace` behavior differs across Unix and Windows by necessity.

## Test/build signals
- Unit tests cover successful argfile generation plus newline and invalid-UTF-8 rejection paths.
- Debug-only `__CARGO_TEST_FORCE_ARGFILE` provides deterministic argfile coverage for broader tests.
