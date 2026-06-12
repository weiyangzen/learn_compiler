# Research: sources/gcc/libgcc/config/pru/pru-divmod.h

## Purpose
This header is the shared C template that generates PRU signed and unsigned divide/modulo helpers for multiple integer widths.

## Important APIs/Data Structures
- Template-declared/generated functions:
  - `C3(udivmod,NAME_MODE,4)`
  - `C3(__gnu_div,NAME_MODE,3)`
  - `C3(__gnu_mod,NAME_MODE,3)`
  - `C3(__gnu_udiv,NAME_MODE,3)`
  - `C3(__gnu_umod,NAME_MODE,3)`
- Required template parameters: `UINT_TYPE`, `SINT_TYPE`, `BITS_MINUS_1`, `NAME_MODE`.

## Control Flow
- `udivmod*4` implements classic shift/subtract restoring division:
  - left-shift denominator and bit mask until aligned,
  - repeatedly subtract when `num >= den`,
  - accumulate quotient bits or leave the remainder in `num`.
- Signed wrappers normalize operand signs, call the unsigned core, then negate the quotient or remainder as needed.

## Dependencies
- Depends on typedef and token-pasting macros supplied by the including wrapper files.
- Assumes two’s-complement negation and expected C shift behavior for unsigned types.

## Integration Points
- Included by `lib2divQI.c`, `lib2divHI.c`, and `lib2divSI.c`.
- Generates both generic GNU helper names and PRU ABI-renamed helpers depending on wrapper macros.

## Risks
- Division-by-zero handling is implicit and not guarded here; behavior depends on the loop and caller expectations.
- Signed negation of the most negative value can be problematic in pure C if callers ever hit that edge.

## Test/Build Signals
- Validation should emphasize signed edge cases, modulo sign rules, and width-specific correctness across QI/HI/SI instantiations.
