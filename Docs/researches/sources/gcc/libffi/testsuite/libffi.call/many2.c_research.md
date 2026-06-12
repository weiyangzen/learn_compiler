# Research: sources/gcc/libffi/testsuite/libffi.call/many2.c

## Purpose
Regression for passing multiple `uint8_t` arguments without unintended widening/sign issues. It specifically targets PR45677.

## Important APIs/Data Structures
- `NARGS = 7`.
- `foo(uint8_t ... x7)` sums the arguments; `bar` forwards to `foo` and is tagged `ABI_ATTR`.
- Arrays `ffitypes[NARGS]`, `args[NARGS]`, and `argptrs[NARGS]`.

## Control Flow
- Marks all seven libffi argument types as `ffi_type_uint8`.
- Prepares a CIF returning `ffi_type_uint8`.
- Initializes argument bytes to `0..6`, invokes `bar` through `ffi_call`, and checks that the result is `21`.

## Dependencies
- `ffitest.h`.
- Optional `__attribute__((noinline))` on `foo` to keep the forwarding structure visible to the compiler.

## Integration Points
- Complements `promotion.c` and `negint.c` by covering small integer transport with a fixed unsigned width.
- The extra forwarding layer through `bar` avoids trivially collapsing the whole test into compile-time arithmetic.

## Risks
- Coverage is limited to unsigned 8-bit parameters and return type.
- If the compiler aggressively optimizes despite `noinline`, diagnostic value could shrink, though the ffi path still has to marshal seven bytes.

## Test/Build Signals
- A single `CHECK(result == 21)` is the oracle.
- The PR reference marks it as a bug-driven regression rather than generic smoke coverage.
