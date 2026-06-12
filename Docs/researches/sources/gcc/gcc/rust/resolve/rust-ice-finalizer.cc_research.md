# Research: sources/gcc/gcc/rust/resolve/rust-ice-finalizer.cc

## Purpose
This file implements the custom diagnostic finalizer used for the intentional `break rust` / `break gcc` internal-compiler-error Easter egg.

## Important APIs/Data Structures
- `Resolver::funny_ice_text_finalizer(...)`: `ATTRIBUTE_NORETURN` function that replaces the normal ICE text finalizer.
- It depends on GCC diagnostics types such as `diagnostics::text_sink`, `diagnostic_info`, and `diagnostics::kind`.

## Control Flow
The function asserts that the diagnostic kind is `ice_nobt`, delegates formatting to `diagnostics::default_text_finalizer(...)`, prints an extra line to `stderr`, and then exits the process with `ICE_EXIT_CODE`.

## Dependencies
Only `rust-ice-finalizer.h` is included here, but that header brings in the GCC diagnostic interfaces and linemap support.

## Integration Points
`Late::visit(AST::IdentifierExpr&)` installs this finalizer on `global_dc` when it detects the unresolved `break rust` / `break gcc` pattern. The function is therefore a late-resolution side effect rather than a general diagnostics utility.

## Risks
This function terminates the compiler unconditionally, so it bypasses any later cleanup or aggregation logic. Its behavior is intentionally non-standard and should remain tightly scoped to the Easter-egg path.

## Test/Build Signals
The implementation is tiny and guarded by an assertion on diagnostic kind. There are no local tests; its correctness is mostly that it compiles and prints the expected message when the caller intentionally triggers it.
