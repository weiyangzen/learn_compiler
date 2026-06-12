# Research: sources/gcc/libgcc/config/visium/memcpy.c

## Purpose
This file provides hand-unrolled Visium memcpy kernels that are meant to stay synchronized with the equivalent implementation in newlib. It offers separate entry points for long-word, word, and byte-oriented copies.

## Important APIs/Data Structures
The exported APIs are `__long_int_memcpy`, `__wrd_memcpy`, and `__byt_memcpy`. Internal workers are `__int_memcpy`, `__shrt_int_memcpy`, and `__byte_memcpy`, backed by many `MOVE_N_OBJECTS` macros and an `INST_BARRIER` macro that emits an empty memory clobber.

## Control Flow
Each internal worker treats `n` as a count in its chosen element width, uses a `switch (value & 0x1f)` to dispatch a remainder copy sequence composed from the unrolled `MOVE_*` macros, and then runs a loop over `value >> 5` full 32-element blocks. The public wrappers simply select the right internal worker, with `__long_int_memcpy` omitted on `__VISIUM_ARCH_BMI__`.

## Dependencies
The file depends on `<stddef.h>`, its companion header `memcpy.h`, and Visium code-generation behavior that benefits from the chosen unroll pattern. The implementation is otherwise self-contained C with inline assembly barriers only.

## Integration Points
These routines are target runtime helpers and are explicitly documented as needing to stay in sync with `newlib/libc/machine/visium/memcpy.c`. That makes the file part of both libgcc and libc performance/correctness expectations for Visium.

## Risks
The code is specialized for memcpy semantics, so overlapping ranges are not handled safely. The file also carries a comment admitting stalls for certain low-bit patterns, which means performance tuning is still imperfect and tightly coupled to the Visium pipeline.

## Test/Build Signals
The sync comment is a strong maintenance signal: changes here should be mirrored in newlib. There are no local tests in the file, so validation is mainly build success plus runtime correctness/performance testing across the three exported widths.
