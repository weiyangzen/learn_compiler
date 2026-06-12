# Research: sources/gcc/libgcc/config/xtensa/lib2funcs.S

## Purpose
This file contains Xtensa libgcc2 support routines that are not ordinary arithmetic helpers: register-window spilling, nonlocal-goto state restoration, and trampoline cache synchronization.

## Important APIs/Data Structures
The exported symbols are `__xtensa_libgcc_window_spill`, `__xtensa_nonlocal_goto`, and `__xtensa_sync_caches`. There are no C structs, but the file relies heavily on Xtensa frame-save-area layout, the saved return-address encoding, and cache line geometry macros such as `XCHAL_DCACHE_LINEWIDTH` and `XCHAL_ICACHE_LINEWIDTH`.

## Control Flow
`__xtensa_libgcc_window_spill` exists only for windowed, non-CALL0 ABIs and recursively forces all but the current register window to spill to stack save areas. `__xtensa_nonlocal_goto` first calls that spill helper, then walks saved stack frames using `prev`, `cur`, and `next` stack pointers until it passes the target frame pointer, copies the saved `a0`-`a3` values into the current save area, and synthesizes a return address that jumps directly to the goto handler.

`__xtensa_sync_caches` computes how many data-cache and instruction-cache lines may cover the maximum trampoline size, flushes the data cache with `dhwb`, invalidates the instruction cache with `ihi`, and fences the whole sequence with `isync`.

## Dependencies
It depends on `xtensa-config-builtin.h`, Xtensa cache and register-window feature macros, and ABI-specific return instructions (`retw` vs `ret`). On Linux/ELF it also emits `.note.GNU-stack`.

## Integration Points
These helpers support compiler features rather than ordinary arithmetic: nested-function trampolines, cache coherence after code generation, and nonlocal gotos in the windowed ABI. They are part of the low-level runtime contract between GCC-generated Xtensa code and the hardware execution model.

## Risks
The file encodes intimate assumptions about save-area layout, return-address high bits, and cache line sizing. A mismatch between backend frame generation and these routines would be catastrophic and difficult to diagnose because the failures occur in control-transfer paths.

## Test/Build Signals
Feature guards provide a strong structural signal, especially that some routines only exist for windowed non-CALL0 targets. Meaningful validation requires exercising nested functions, trampolines, and nonlocal goto behavior on real Xtensa configurations with and without caches.
