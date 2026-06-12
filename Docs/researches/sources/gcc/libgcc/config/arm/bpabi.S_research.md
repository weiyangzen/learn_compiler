# Research: sources/gcc/libgcc/config/arm/bpabi.S

## Purpose
Implements miscellaneous ARM BPABI helper routines for ARM/Thumb-2 capable targets. It provides compare wrappers plus 64-bit signed and unsigned divide/mod entry points under `__aeabi_*` names.

## Important APIs/Data Structures
Exports helpers such as `aeabi_lcmp`, `aeabi_ulcmp`, `aeabi_ldivmod`, and `aeabi_uldivmod`, and defines internal macros `test_div_by_zero`, `push_for_divide`, and `pop_for_divide`. It also emits `.cfi` unwind directives and EABI alignment-preservation attributes.

## Control Flow
The comparison routines map signed or unsigned 64-bit comparisons to BPABI-required `-1/0/1` return values. The divide/mod helpers first tail-call `__aeabi_ldiv0` on divide-by-zero after synthesizing BPABI-specified saturated results, otherwise they normalize signs as needed, push a remainder pointer plus link state, call `__udivmoddi4`, and post-process quotient and remainder signs before returning.

## Dependencies
Depends on shared ARM libgcc macros like `ARM_FUNC_START`, `RET`, `do_it`, and register aliases, plus external helpers `__udivmoddi4` and `__aeabi_ldiv0`. It is sensitive to architecture features like Thumb-2 and `LDRD/STRD` availability.

## Integration Points
This is the main BPABI assembly glue for non-v6m ARM builds. Compiler-emitted EABI helper calls for 64-bit division and comparison resolve here, while the heavy arithmetic is delegated to more generic libgcc routines.

## Risks
The divide helpers interleave ABI-preserving stack frame setup, sign normalization, unwind metadata, and tail-call divide-by-zero behavior, making them easy to break with small edits. Architecture-conditional stack setup (`LDRD/STRD` versus push/pop) also means multiple calling-sequence variants need testing.

## Test/Build Signals
Successful EABI linkage and correct unwinding metadata are key build/runtime signals. Tests should cover divide-by-zero dispatch, all sign combinations for signed division, unsigned division, remainder placement in `r2:r3`, and compare helper return values.
