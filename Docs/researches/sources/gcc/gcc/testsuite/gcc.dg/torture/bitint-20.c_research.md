# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-20.c

## Purpose
- Signed companion to `bitint-19.c`, checking division and remainder on signed wide `_BitInt` values.
- Focuses on sign rules for quotient and modulo across 135-bit, 192-bit, and 575-bit widths.

## Important APIs/Data Structures
- `test_135(_BitInt(135) *p, _BitInt(39) *q, int i)`
- `test_192(_BitInt(192) *p, _BitInt(62) *q, int i)`
- `test_575(_BitInt(575) *p, _BitInt(125) *q, int i)`
- Each seven-element block in `p` holds inputs and four generated outputs.

## Control Flow
- Helpers compute `p[0] / p[1]`, `p[2] / *q`, and two modulo operations.
- `main` iterates over four signed test blocks per width, invokes the corresponding helper, and checks the computed slots against embedded expected outputs.

## Dependencies
- `target { bitint && int32plus }`
- Strict C23 `_BitInt` support.
- `noipa` prevents helpers from being folded away.

## Integration Points
- Runtime validation of signed division/modulo lowering for wide integers.
- Complements the unsigned coverage in `bitint-19.c` by stressing sign propagation and remainder conventions.

## Risks
- Signed division on custom widths can mis-handle negative operands or remainder sign.
- Narrow signed divisor arrays must be sign-extended correctly before the operation.
- Backend helper-call conventions for signed wide division are easy to regress.

## Test/Build Signals
- `dg-do run` with `-std=c23 -pedantic-errors`.
- Requires `bitint` and at least 32-bit `int`.
- Expensive test guards skip some optimized and LTO runs.
