# Research: sources/gcc/libgcc/config/rs6000/eabi-ci.S

## Purpose
Supplies labeled start markers for EABI special sections and the prologue of `__init`/`__fini`.

## Important APIs/data structures
- Defines symbols such as `__GOT_START__`, `__GOT1_START__`, `__GOT2_START__`, `__FIXUP_START__`, `__CTOR_LIST__`, `__DTOR_LIST__`, `__SDATA_START__`, `_SDA_BASE_`, `_SDA2_BASE_`, `__EXCEPT_START__`, and `__EH_FRAME_BEGIN__`.
- Begins `__init` and `__fini`.

## Control flow
- There is no dynamic logic except the opening prologue instructions for `__init` and `__fini`; most of the file contributes section boundary labels.

## Dependencies
- Includes `ppc-asm.h`.
- Active only for non-`__powerpc64__` builds.

## Integration points
- Linked first in EABI environments so relocation/setup code can find the starts of special sections.

## Risks
- These marker symbols are linker/CRT contracts; renaming or relocating them breaks EABI startup and relocation logic.

## Test/build signals
- Correctness is visible through successful linking and startup with EABI relocation and constructor/destructor processing.

