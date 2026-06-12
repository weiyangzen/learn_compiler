# Research: sources/gcc/libgcc/config/arm/linux-atomic.c

## Purpose
This source implements ARM Linux EABI support for legacy `__sync_*` atomic builtins on 1-, 2-, and 4-byte objects using the kernel helper page for compare-exchange and memory barriers.

## Important APIs/data structures
- Kernel helper bindings: `__kernel_cmpxchg` at `0xffff0fc0` and `__kernel_dmb` at `0xffff0fa0`.
- FDPIC shims: `__fdpic_cmpxchg` and `__fdpic_dmb` provide callable wrappers when direct helper dereference would generate invalid FDPIC call sequences.
- Generated atomic families for 4-byte words: fetch-and-op, op-and-fetch, compare-and-swap, test-and-set, lock-release, and `__sync_synchronize`.
- Generated subword families for `short` and `signed char` via `SUBWORD_SYNC_OP`, `SUBWORD_VAL_CAS`, `SUBWORD_BOOL_CAS`, and `SUBWORD_TEST_AND_SET`.
- Endianness support constants: `INVERT_MASK_1`, `INVERT_MASK_2`, `MASK_1`, and `MASK_2`.

## Control flow
- Full-word operations repeatedly load the current word, compute a candidate replacement, and retry `__kernel_cmpxchg` until success.
- Subword operations align the pointer down to the containing word, derive `shift` and `mask` based on byte offset and endianness, then update the target field inside a CAS loop.
- Value-returning CAS helpers early-return the observed old subword when it does not match the requested `oldval`.
- `__sync_synchronize` is a thin wrapper around the kernel DMB helper.
- `__sync_lock_release_*` performs a barrier then writes zero to the lock location, matching release semantics.

## Dependencies
- Depends on Linux ARM helper-page ABI and its fixed virtual addresses.
- Uses inline assembly only for the FDPIC trampoline case.
- The 64-bit case is intentionally delegated to `linux-atomic-64bit.c`.

## Integration points
- GCC-generated ARM Linux code calls these helpers for legacy `__sync_*` builtins when inline atomics are unavailable or undesirable.
- FDPIC support lets the same source participate in ARM FDPIC environments without changing caller ABI.
- Endianness-aware mask/shift logic integrates this implementation across both little- and big-endian ARM Linux configurations.

## Risks
- Pointer-to-word aliasing and subword mask surgery are subtle; endianness or alignment mistakes would corrupt neighboring fields.
- Correctness depends on Linux helper-page semantics remaining stable.
- Legacy `__sync_*` builtins have strong ordering expectations, so barrier placement and retry loops are critical.
- The implementation is Linux-only despite generic-looking symbol names.

## Test/build signals
- Separate generation macros for full-word and subword operations show deliberate coverage of 1-, 2-, and 4-byte builtin lowering.
- Conditional `__FDPIC__` code is a build signal that this file participates in multiple ARM ABI variants.
- `__sync_lock_release_8` is declared here even though 64-bit CAS lives elsewhere, confirming cross-file coordination for the complete symbol family.
