# Research: sources/gcc/libgcc/config/pa/sync-libfuncs.c

## Purpose
This file implements PA-RISC fallback `__sync_*` libfuncs using a single global spin lock. It provides atomic fetch-op, compare-and-swap, and lock primitives for widths 1, 2, 4, and 8 bytes on systems where lock-free subword atomics are not directly exposed.

## Important APIs/Data Structures
- Global lock: `static ldcw_t __atomicity_lock = 1`, aligned for `ldcw`.
- Lock helpers: `__sync_spin_lock`, `__sync_spin_unlock`.
- Width-specific load/store helpers: `atomic_load_{1,2,4,8}` and `atomic_store_{1,2,4,8}`.
- Generated libfunc families:
  - `__sync_fetch_and_*_{1,2,4,8}`
  - `__sync_*_and_fetch_{1,2,4,8}`
  - `__sync_val_compare_and_swap_*`
  - `__sync_bool_compare_and_swap_*`
  - `__sync_lock_test_and_set_*`
  - `__sync_lock_release_*`
  - `__sync_lock_load_*`
- Uses PA `ldcw` or `ldcw,co` as the lock acquisition primitive.

## Control Flow
- Each public libfunc takes the global spin lock, performs a plain load/compute/store sequence on the target object, and releases the lock.
- 64-bit loads/stores on 32-bit hard-float PA without `__SOFTFP__` route through FP registers and stack temporaries to get atomic-width transfers.
- Macro families instantiate the same critical-section structure for each width and operation.

## Dependencies
- Depends on PA memory-ordering behavior and the `ldcw` instruction as a full barrier.
- Conditional 64-bit access strategy depends on `__LP64__` and `__SOFTFP__`.
- Visibility policy changes for HP-UX 32-bit versus other targets.

## Integration Points
- Used by GCC-generated `__sync_*` builtin lowering when target code cannot inline an atomic sequence.
- Provides the ABI-visible atomic runtime surface for PA libgcc users.

## Risks
- Global lock serializes all atomics, so performance and contention can be poor.
- Correctness depends on the lock variable alignment and the ordered-release store in `__sync_spin_unlock`.
- The 32-bit hard-float 64-bit load/store path is subtle and stack/FP-register sensitive.

## Test/Build Signals
- Relevant validation includes multithreaded atomic semantics, width-specific compare-and-swap tests, and 64-bit atomics on 32-bit PA hard-float.
- The comments explicitly describe out-of-order PA-8000 behavior, indicating memory-order tests are a key signal.
