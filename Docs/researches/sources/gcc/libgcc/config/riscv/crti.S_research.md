# Research: sources/gcc/libgcc/config/riscv/crti.S

## Purpose
This file intentionally provides no `.init` prologue code for RISC-V because the target uses `.init_array`/`.fini_array` exclusively.

## Important APIs/Data Structures
- Includes `riscv-asm.h`, but defines no functions or sections of its own.

## Control Flow
- No runtime control flow; the file is intentionally empty except for the include.

## Dependencies
- Depends on toolchain support for `.init_array`/`.fini_array`.

## Integration Points
- Participates in crt object build layout so the standard `crti.o` filename exists even though no prologue body is needed.

## Risks
- If a platform variant later requires legacy `.init` handling, this empty file would be insufficient.

## Test/Build Signals
- Validation is mainly successful startup/termination sequencing through array-based constructors/destructors.
