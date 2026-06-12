# Research: sources/gcc/libgcc/config/pru/softmpyll.c

## Purpose
This file instantiates the PRU software multiply template for 64-bit unsigned integers.

## Important APIs/Data Structures
- `typedef unsigned int uint64_type __attribute__((mode (DI)));`
- Template parameters:
  - `UINT_TYPE uint64_type`
  - `NAME_MODE ll`
- Includes `pru-softmpy.h`.

## Control Flow
- No local runtime code beyond template instantiation; it emits the 64-bit software multiply helper.

## Dependencies
- Depends on `pru-softmpy.h` and the wrapper macros in this file.

## Integration Points
- 64-bit software multiply fallback for PRU targets that need an ABI helper rather than assembly `mpyll`.

## Risks
- Performance is linear in set bits / width and will be slower than the assembly helper.

## Test/Build Signals
- Validate 64-bit multiply behavior across cross-term-heavy operands and overflow-wrap cases.
