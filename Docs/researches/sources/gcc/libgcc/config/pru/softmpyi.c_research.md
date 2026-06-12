# Research: sources/gcc/libgcc/config/pru/softmpyi.c

## Purpose
This file instantiates the PRU software multiply template for 32-bit unsigned integers.

## Important APIs/Data Structures
- `typedef unsigned int uint32_type __attribute__((mode (SI)));`
- Template parameters:
  - `UINT_TYPE uint32_type`
  - `NAME_MODE i`
- Includes `pru-softmpy.h`.

## Control Flow
- No local logic; inclusion of `pru-softmpy.h` emits `__pruabi_softmpyi`.

## Dependencies
- Depends on `pru-softmpy.h` and the token-pasting macros defined here.

## Integration Points
- Provides a software multiply fallback/helper for 32-bit PRU integer multiplication.

## Risks
- All algorithmic behavior is inherited from the shared template.

## Test/Build Signals
- Validate symbol emission and 32-bit multiply results, especially overflow-wrap behavior.
