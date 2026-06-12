# Research: sources/gcc/libgcc/config/rl78/divmodqi.S

## Purpose
This file implements 8-bit signed and unsigned divide/modulo helpers for RL78 using a shared assembly template.

## Important APIs/Data Structures
- Generated internal helpers:
  - `__generic_qidiv`
  - `__generic_qimod`
- Exported helpers:
  - `___udivqi3`, `___umodqi3`
  - `___divqi3`, `___modqi3`
- Macro `MAKE_GENERIC(which, need_result)` emits quotient-producing and remainder-producing cores.

## Control Flow
- The generic core compares numerator and denominator, handles trivial `<`, `==`, or zero-divisor cases, then uses shift/subtract restoring division on 8-bit values.
- Signed wrappers mutate the stack operands to positive values, remember signs in `d/e`, call the generic unsigned helper, then restore stack operands and negate the quotient or remainder when required.

## Dependencies
- Depends on `vregs.h` and RL78 byte/flag operations.

## Integration Points
- Provides QImode divide/mod libgcc helpers for RL78.

## Risks
- The signed wrappers directly patch stack arguments in place; mistakes can leak modified operands back to callers or corrupt nested logic.
- Zero-divisor handling returns zero in the generic core rather than trapping.

## Test/Build Signals
- Key tests are all 8-bit sign combinations, zero-divisor convention, and remainder-sign rules.
