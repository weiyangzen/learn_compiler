# Research: sources/gcc/libffi/testsuite/libffi.call/negint.c

## Purpose
Checks that negative signed integers of different widths are passed through libffi without losing sign.

## Important APIs/Data Structures
- Target `checking(int, short, signed char) -> int`.
- Uses `ffi_type_sint`, `ffi_type_sshort`, and `ffi_type_schar`.
- Result captured in `ffi_arg rint`.

## Control Flow
- Prepares a three-argument CIF returning `sint`.
- Initializes negative values `-6`, `-12`, and `-1`.
- Calls `checking` directly and through `ffi_call`, prints both results, and asserts the ffi result is nonzero.

## Dependencies
- `ffitest.h`.

## Integration Points
- Sits alongside `promotion.c` and `many2.c` as small-integer transport coverage.
- Focuses on sign extension rather than promotion arithmetic.

## Risks
- The final assertion only checks truthiness, not strict equality with the direct call, although the printed comparison helps manual diagnosis.
- Limited to three signed widths.

## Test/Build Signals
- Printed `<ffi> vs <direct>` line.
- Passing means all three negative values retained sign correctly through the call interface.
