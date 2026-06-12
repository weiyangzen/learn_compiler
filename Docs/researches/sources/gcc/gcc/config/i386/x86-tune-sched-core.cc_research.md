# Research: sources/gcc/gcc/config/i386/x86-tune-sched-core.cc

## Purpose
This file implements Core 2 / early Core i7 decoder-aware multipass scheduling hooks for the x86 backend. It models per-cycle instruction fetch and decoder limits so that Haifa multipass scheduling does not choose a set of instructions the front end could not decode together, with special emphasis on forcing long instructions onto the primary decoder.

## Important APIs/data structures
- Global decoder parameters:
  - `core2i7_secondary_decoder_max_insn_size`
  - `core2i7_ifetch_block_size`
  - `core2i7_ifetch_block_max_insns`
- Persistent scheduler state is stored in `ix86_first_cycle_multipass_data`, an instance of `struct ix86_first_cycle_multipass_data_` shared across `max_issue` rounds in one cycle.
- Hook functions:
  - `core2i7_first_cycle_multipass_init`
  - `core2i7_dfa_post_advance_cycle`
  - `core2i7_first_cycle_multipass_begin`
  - `core2i7_first_cycle_multipass_issue`
  - `core2i7_first_cycle_multipass_backtrack`
  - `core2i7_first_cycle_multipass_end`
  - `core2i7_first_cycle_multipass_fini`
- `core2i7_first_cycle_multipass_filter_ready_try` is the key helper that masks out unissuable candidates in the scheduler’s `ready_try` array.
- `ix86_core2i7_init_hooks` installs all of these handlers into `targetm.sched`.

## Control flow
- `ix86_core2i7_init_hooks` binds the hook table and sets fixed decoder parameters: secondary decoder max size `8`, fetch block size `16`, and max decoded instructions per cycle `6`.
- At setup, `core2i7_first_cycle_multipass_init` clears tracked fetch-block length, instruction count, and bitmap state.
- On each cycle boundary, `core2i7_dfa_post_advance_cycle` resets fetch-block counters and asserts the previous cycle stayed within limits.
- At the start of a new multipass round, `core2i7_first_cycle_multipass_begin` restores state saved from the end of the prior round, then filters `ready_try` so impossible candidates are masked out before lookahead.
- During tentative issuance, `core2i7_first_cycle_multipass_issue`:
  - Computes the minimum instruction size with `ix86_min_insn_size`.
  - Updates fetch-block byte and instruction counters.
  - Allocates or resizes an `sbitmap` to remember which `ready_try` entries were newly masked by this speculative choice.
  - Re-runs filtering with `first_cycle_insn_p = false`, which activates the rule that long instructions cannot use secondary decoders.
- If the scheduler backtracks, `core2i7_first_cycle_multipass_backtrack` walks the saved bitmap and clears the corresponding `ready_try` masks.
- When a solution is accepted, `core2i7_first_cycle_multipass_end` copies the selected state into the persistent per-cycle storage for the next round.
- Finalization frees the bitmap in `core2i7_first_cycle_multipass_fini`.

## Dependencies
- Depends on GCC scheduling infrastructure in `sched-int.h` and target hook plumbing in `target.h`.
- Uses `get_ready_element`, `ix86_min_insn_size`, and bitmap helpers such as `sbitmap_alloc`, `sbitmap_resize`, `bitmap_set_bit`, `bitmap_clear`, and `EXECUTE_IF_SET_IN_BITMAP`.
- Assumes the layout of `struct ix86_first_cycle_multipass_data_` is defined elsewhere and includes fetch-block counters plus bitmap fields used here.

## Integration points
- The entire file is an implementation of `targetm.sched` callbacks, so its integration point is the generic scheduler rather than ad hoc calls from other backend code.
- Decoder filtering influences `max_issue` search space directly by editing `ready_try`, which changes which candidate instruction bundles the scheduler is allowed to consider.
- The model composes with DFA scheduling: this file does not replace resource automata, it adds front-end fetch/decode restrictions on top of them.

## Risks
- The file relies on `ix86_min_insn_size`, which is a lower bound rather than a full final encoding length. If that estimate is optimistic, the decoder model can admit bundles that real encoding would overflow.
- Decoder parameters are hard-coded for one family. Reusing the hook accidentally on another Intel core with different front-end limits would be wrong.
- Backtracking correctness depends on `ready_try_change` tracking only bits introduced by the current speculative issue. Any mismatch there can leave candidates incorrectly masked or unmasked.
- The state structure is shared across rounds in a cycle, so hook ordering in the scheduler must remain consistent.

## Test/build signals
- Build signal: hook signature or target hook table changes should cause compile-time failures here.
- Behavioral signal: scheduler debugging around `max_issue` should show candidate masking consistent with 16-byte fetch blocks, 6 decoded instructions, and primary-decoder-only handling for long instructions after the first slot.
- Memory-safety signal: repeated scheduling passes should not leak bitmaps because `core2i7_first_cycle_multipass_fini` frees `ready_try_change`.
- Performance/regression signal: instruction streams with many long encodings or dense bundles are the best cases to detect whether the decoder-aware filtering still improves or at least preserves Core 2 / i7 schedule quality.
