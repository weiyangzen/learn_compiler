# Research: sources/gcc/libgcc/config/riscv/crtn.S

## Purpose
Like `crti.S`, this file is an intentionally empty RISC-V crt terminator because `.init_array`/`.fini_array` supersede legacy `.init`/`.fini` epilogues.

## Important APIs/Data Structures
- Only includes `riscv-asm.h`.

## Control Flow
- No runtime code.

## Dependencies
- Depends on array-based init/fini processing in the toolchain/runtime.

## Integration Points
- Exists so the expected `crtn.o` artifact is present in crt builds.

## Risks
- Same as `crti.S`: if legacy section epilogues become necessary, this stub would need expansion.

## Test/Build Signals
- Constructor/destructor sequencing tests are the practical validation.
