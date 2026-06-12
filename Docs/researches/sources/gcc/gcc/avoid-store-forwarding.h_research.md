# Research: sources/gcc/gcc/avoid-store-forwarding.h

## Purpose
`avoid-store-forwarding.h` declares the per-candidate record used by the RTL avoid-store-forwarding pass. It is a narrow data-sharing header between the pass implementation and any code that needs the candidate structure layout.

## Important APIs/Data Structures
- `struct store_fwd_info`: aggregates all state for one store considered during a store-forwarding rewrite.
  - `rtx_insn *store_insn`: original store instruction.
  - `rtx store_mem`: cached `SET_DEST(single_set(store_insn))`.
  - `rtx mov_reg`: temporary register used to preserve the stored value.
  - `rtx_insn *bits_insert_insns`: synthesized instruction chain that merges the stored bits into the loaded value.
  - `rtx_insn *save_store_value_insn`: move from original store source into `mov_reg`.
  - `rtx_insn *store_saved_value_insn`: re-emitted store from `mov_reg` after the load.
  - `HOST_WIDE_INT offset`: byte offset of the store inside the wider load.
  - `unsigned int insn_cnt`: instruction-order index used for distance limiting.
  - `bool remove`: marks the candidate for removal from the current candidate vector.
  - `bool forwarded`: marks that the candidate participates in a forwarding set.

## Control Flow
1. `avoid-store-forwarding.cc` creates a `store_fwd_info` for each simple store seen during a basic-block scan.
2. The pass mutates fields in place as it determines legality and profitability:
   - initial discovery fills `store_insn`, `store_mem`, `insn_cnt`, and boolean flags,
   - forwarding detection computes `offset` and marks `forwarded`,
   - transformation planning fills the temporary register and synthesized instruction pointers,
   - removal filtering consults `remove`.
3. Successfully transformed candidates are emitted using the stored generated instruction handles; failed candidates are simply dropped from the vector.

## Dependencies
- Assumes GCC RTL core types are already available:
  - `rtx`
  - `rtx_insn`
  - `HOST_WIDE_INT`
- The header itself includes no other headers, so include order matters for consumers.

## Integration Points
- Directly consumed by `avoid-store-forwarding.cc`.
- The target hook `targetm.avoid_store_forwarding_p(...)` receives vectors of these records, so the struct also forms part of the target/backend integration contract for profitability decisions.
- The layout is transformation-oriented rather than analysis-oriented: it stores both discovered facts and the generated replacement insns needed later for emission.

## Risks
- Most members are raw pointers into RTL instruction objects or instruction chains. Their validity depends on careful sequencing of emission and deletion in the pass.
- Because the struct has no constructor, the pass must initialize all fields explicitly before use; missed initialization would be easy to introduce during future edits.
- The header does not document invariants beyond comments, so consumers need to infer when fields are valid from the pass implementation.

## Test/Build Signals
- There is no standalone build or runtime logic here; verification comes from successful compilation of `avoid-store-forwarding.cc` and any target hook consuming `store_fwd_info`.
- The presence of transformation-specific fields like `bits_insert_insns` and `store_saved_value_insn` signals that dump-based and stats-based pass tests, not unit tests, are the intended validation path.
