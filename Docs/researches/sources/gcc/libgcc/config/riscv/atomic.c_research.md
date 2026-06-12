# Research: sources/gcc/libgcc/config/riscv/atomic.c

## Purpose
This file implements legacy subword `__sync_*` atomics for RISC-V targets that have the atomic extension, using 32-bit LR/SC loops to update 8-bit and 16-bit objects inside aligned words.

## Important APIs/Data Structures
- Macro generators:
  - `GENERATE_FETCH_AND_OP`
  - `GENERATE_COMPARE_AND_SWAP`
  - `GENERATE_ALL`
- Generated entry points for widths `1` and `2`:
  - `__sync_fetch_and_{add,sub,and,xor,or,nand}_{1,2}`
  - `__sync_{add,sub,and,xor,or,nand}_and_fetch_{1,2}`
  - `__sync_val_compare_and_swap_{1,2}`
  - `__sync_bool_compare_and_swap_{1,2}`
- Uses LR/SC instructions `lr.w.aqrl` and `sc.w.rl`.

## Control Flow
- Each helper computes the containing aligned word address, byte shift, and field mask.
- The LR/SC loop loads the whole word, edits just the target subword, then retries until `sc.w` succeeds.
- Compare-and-swap first checks the masked old subword against the expected value and skips the store if they differ.
- `_and_fetch` variants call the fetch variant and then compute the post-op value in C.

## Dependencies
- Compiled only when `__riscv_atomic` is defined.
- Assumes subword objects fit within a single 32-bit aligned word.
- Mirrors logic in GCC’s `sync.md`, as noted in comments.

## Integration Points
- ABI-visible fallback libfuncs for code using `__sync_*` builtins on RISC-V.
- Complements inlined atomic expansion when the compiler chooses runtime calls.

## Risks
- Mask/shift logic is sensitive to endianness and pointer alignment assumptions.
- Only supports subword operations via 32-bit LR/SC; wider atomics are elsewhere.
- If object spans a word boundary, these helpers are not appropriate.

## Test/Build Signals
- Important tests include byte/halfword atomics at all offsets within a word, CAS success/failure paths, and multithreaded retry behavior.
