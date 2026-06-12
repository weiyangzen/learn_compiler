# Research: sources/gcc/gcc/m2/mc-boot/GM2EXCEPTION.h

## Purpose
`GM2EXCEPTION.h` declares the Modula-2 exception enumeration and the public runtime query helpers for exception-state inspection.

## Important APIs/data structures
- Defines the `M2EXCEPTION_M2Exceptions` enum, covering index, range, case-select, invalid-location, function, whole-value, division, real/complex, protection, system, coroutine, and exception-state errors.
- Declares `M2EXCEPTION_M2Exception` to return the current exception kind.
- Declares `M2EXCEPTION_IsM2Exception` to test whether the current context is exceptional.

## Control flow
- The interface suggests a two-step safe usage pattern: test with `M2EXCEPTION_IsM2Exception`, then fetch the specific exception with `M2EXCEPTION_M2Exception`.
- The enum order is significant because the implementation casts raw runtime exception numbers into this type.

## Dependencies
- Includes `config.h`, `system.h`, and `<stdbool.h>`.
- Uses `_M2EXCEPTION_C` / `EXTERN` for symbol declaration control.

## Integration points
- Generated Modula-2 code and runtime support layers can include this header to talk about exception kinds without reaching into the lower-level `RTExceptions` subsystem.
- The enum provides a stable named contract for exception categories at the C ABI boundary.

## Risks
- Any mismatch between this enum ordering and the numbering used by the underlying runtime exception engine would produce wrong classifications.
- The interface does not describe that `M2EXCEPTION_M2Exception` can raise when no current exception exists; consumers need that knowledge from implementation semantics.

## Test/build signals
- Build compatibility depends on this enum remaining synchronized with the exception runtime.
- Because the header is tiny and central, even small ABI changes here would have broad impact across generated Modula-2 exception consumers.
