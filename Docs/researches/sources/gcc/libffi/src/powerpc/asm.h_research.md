# Research: sources/gcc/libffi/src/powerpc/asm.h

## Purpose
This header provides PowerPC assembly portability macros used by hand-written `libffi` assembly sources. It standardizes symbol declarations, alignment, optional profiling hooks, and PIC call indirection.

## Important APIs/Data Structures
- `ENTRY`, `EFFI_ALIGN`, `END`
- `CALL_MCOUNT`
- `ASM_GLOBAL_DIRECTIVE`, `ASM_TYPE_DIRECTIVE`, `ASM_SIZE_DIRECTIVE`
- `JUMPTARGET(name)` for PIC vs non-PIC branch targets
- `L(x)` for local labels

## Control Flow
There is no runtime control flow here, but the macros shape every assembly function prologue and symbol export in the PowerPC backend. `CALL_MCOUNT` conditionally injects profiling support, and `EFFI_ALIGN` emits aligned entry points with optional nop padding.

## Dependencies
- Consumed by PowerPC assembly files, especially those using `ENTRY`/`END`.
- Depends on build-time `PIC` and `PROF` defines.

## Integration Points
- Ensures assembler syntax stays consistent across Darwin, AIX, and ELF-style objects.
- Profiling and PIC behavior here affect how libffi assembly stubs interoperate with system toolchains and linkers.

## Risks
- These macros are low-level infrastructure; a small change can break symbol visibility or shared-library relocation behavior across multiple assembly files.
- The profiling path saves/restores LR in a special way, so incorrect edits can corrupt call-return flow.

## Test/Build Signals
- Best validated indirectly by successful assembly and linkage of PowerPC backends in PIC/non-PIC and profiling/non-profiling configurations.
- The presence of `.type` and `.size` support suggests ELF/shared-library correctness is part of its scope.
