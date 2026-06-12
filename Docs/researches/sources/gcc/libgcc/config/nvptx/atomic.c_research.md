# Research: sources/gcc/libgcc/config/nvptx/atomic.c

## Purpose
This file implements NVPTX subword compare-and-swap helpers for 1-byte and 2-byte objects by composing them over native 4-byte CAS operations.

## Important APIs/Data Structures
The macro `__SYNC_SUBWORD_COMPARE_AND_SWAP(TYPE, SIZE)` generates `__sync_val_compare_and_swap_1`, `__sync_val_compare_and_swap_2`, `__sync_bool_compare_and_swap_1`, and `__sync_bool_compare_and_swap_2`. The code computes `wordptr`, `shift`, `valmask`, and `wordmask` to operate on the containing 32-bit word.

## Control Flow
Each value-returning CAS helper repeatedly reads the containing 32-bit word, extracts the targeted subword, compares it with `oldval`, synthesizes an updated 32-bit word with the new subword, and invokes `__sync_val_compare_and_swap_4`. If the whole-word CAS succeeds, it returns `oldval`; otherwise it retries with the newly observed word. The boolean wrappers reduce the result to success/failure.

## Dependencies
The implementation depends on native 4-byte `__sync_val_compare_and_swap_4` support from the NVPTX environment and on little subword packing through byte shifts in a 32-bit word.

## Integration Points
These helpers fill the gap for GCC's legacy atomic builtins on NVPTX, where 8-bit and 16-bit CAS are not directly supported by the target.

## Risks
The file documents a key risk: if other bytes in the containing word change while the target subword stays equal to `oldval`, the loop can spin for a long time or hang. It also assumes neighboring bytes are safely accessible.

## Test/Build Signals
Signals include emission of the 1-byte and 2-byte CAS symbols and device-side tests for aligned and misaligned subword atomics, with contention scenarios that exercise the retry loop.
