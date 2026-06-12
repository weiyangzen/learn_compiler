# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-log-debug.cc

## Purpose
Provides the current placeholder implementation for builtin `assert!`.

## Important APIs/Data Structures
- `MacroBuiltin::assert_handler(location_t, AST::MacroInvocData&, AST::InvocKind)`.

## Control Flow
The handler only logs `rust_debug("assert!() called")` and returns `AST::Fragment::create_error()`. No argument parsing or AST construction occurs.

## Dependencies
- `rust-ast-fragment.h`, `rust-macro-builtins.h`, `rust-macro-builtins-helpers.h`.

## Integration Points
- Registered in `rust-macro-builtins.cc` as the builtin transcriber for `assert`.
- Because it always returns an error fragment, it effectively marks `assert!` as unsupported in this subset.

## Risks
- Any code relying on `assert!` expansion will fail immediately.
- The debug log without a user-facing `rust_sorry_at` or `rust_error_at` can make unsupported behavior harder to diagnose from compiler output alone.

## Test/Build Signals
- The only observable signal is that expansion produces an error fragment.
- Debug builds may show the trace message `assert!() called`.
