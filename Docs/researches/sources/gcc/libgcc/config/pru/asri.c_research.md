# Research: sources/gcc/libgcc/config/pru/asri.c

## Purpose
This tiny PRU ABI shim exposes arithmetic right shift under the ABI-mandated name `__pruabi_asri`.

## Important APIs/Data Structures
- `int __pruabi_asri(int a, unsigned char shift)`.

## Control Flow
- Single expression: returns `a >> shift`, relying on GCC’s built-in arithmetic-shift semantics for signed integers.

## Dependencies
- No local includes; depends on the compiler generating the correct PRU arithmetic shift sequence.

## Integration Points
- Supplies a named runtime helper required by the PRU ELF ABI when code generation chooses a library call.

## Risks
- Semantics depend on `int` being the expected ABI width and on signed right shift being implemented as arithmetic shift on this target.

## Test/Build Signals
- Validation is straightforward: negative and positive shift cases, especially sign-extension behavior for negative values.
