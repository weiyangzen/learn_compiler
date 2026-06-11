# Research: sources/bpf-next/drivers/android/binder/error.rs

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/error.rs`
- Purpose: Rust error type for Binder operations where the kernel should return a Binder protocol reply (`BR_*`) to userspace instead of only an errno.
- Important symbols:
  - `BinderResult<T> = Result<T, BinderError>`.
  - `BinderError { reply, source }` where `reply` is a Binder return code and `source` optionally carries the originating errno for extended error reporting.
  - Constructors: `new_dead`, `new_frozen`, `new_frozen_oneway`.
  - Conversions from `Error`, `BadFdError`, and `AllocError`.
  - `Debug` implementation prints meaningful protocol names for common cases.
- Dependencies visible here: Binder protocol constants from `defs.rs` and kernel `Error`.
- Integration role:
  - Encodes the distinction between Binder protocol failures (`BR_DEAD_REPLY`, `BR_FROZEN_REPLY`, `BR_TRANSACTION_PENDING_FROZEN`) and ordinary kernel syscall failure. That is central to matching Binder userspace expectations.
- Risks:
  - Callers must preserve both layers: `reply` for protocol behavior and `source` for extended diagnostics. Dropping one loses information.
  - Only a few reply codes have dedicated constructors; other protocol outcomes must be assembled carefully by callers.
- Study notes:
  - This is the Rust counterpart to the C driver’s pattern of setting `return_error`, `return_error_param`, and thread extended error state separately.
