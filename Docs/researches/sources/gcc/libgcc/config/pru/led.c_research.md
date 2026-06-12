# Research: sources/gcc/libgcc/config/pru/led.c

## Purpose
This file implements PRU ABI software-float `double <= double`.

## Important APIs/Data Structures
- `CMPtype __pruabi_led(DFtype a, DFtype b)`.
- Uses `FP_CMP_D(r, A, B, 2, 2)`.

## Control Flow
- Unpacks operands, compares them with the selected unordered-policy parameters, handles exceptions, and returns `r <= 0`.

## Dependencies
- Soft-fp double headers and PRU machine configuration.

## Integration Points
- Lowered `<=` helper for PRU doubles.

## Risks
- The meaning of the `2, 2` compare parameters is target-framework specific and must stay in sync with GCC expectations.

## Test/Build Signals
- Check less-than, equality, greater-than, and NaN cases.
