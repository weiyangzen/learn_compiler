# Research: sources/cargo/crates/cargo-util/src/process_error.rs

## Purpose
Defines Cargo's structured subprocess failure type and helpers for turning platform exit information and captured output into readable diagnostics.

## Important APIs/data structures
- `ProcessError`: fields `desc`, `code`, `stdout`, `stderr`.
- Constructors: `new`, `new_raw`, `could_not_execute`.
- Helpers: `exit_status_to_string`, `is_simple_exit_code`.
- Trait impls: `Display` forwards to `desc`; `std::error::Error` allows chaining into `anyhow`.

## Control flow
- `new` derives a human-readable status string from `ExitStatus` or marks the command as never executed, then delegates to `new_raw`.
- `new_raw` builds `desc`, appending UTF-8 stdout/stderr sections only when non-empty and decodable.
- `exit_status_to_string` dispatches to platform-specific logic:
  - Unix maps terminating signals to names like `SIGSEGV`.
  - Windows decorates raw status codes with known NTSTATUS names.
- `is_simple_exit_code` heuristically distinguishes conventional exit codes from abnormal termination codes.

## Dependencies
- Std only, plus platform modules `libc` on Unix and `windows_sys` on Windows.

## Integration points
- Constructed by `ProcessBuilder` to contextualize launch failures, non-zero exits, and streaming callback failures.
- `exit_status_to_string` is reusable anywhere Cargo wants stable, user-facing process status text.

## Risks
- Output snippets are only included if valid UTF-8; binary output is preserved in fields but omitted from `desc`.
- The Windows "simple" exit-code heuristic is approximate, not authoritative.
- Signal/status naming tables are manual and can lag obscure platform cases.

## Test/build signals
- No local unit tests in this file.
- Build correctness depends on `cfg(unix)`/`cfg(windows)` compiling the appropriate platform branch.
