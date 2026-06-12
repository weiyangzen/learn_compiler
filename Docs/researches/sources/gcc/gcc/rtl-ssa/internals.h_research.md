# Research: sources/gcc/gcc/rtl-ssa/internals.h

## Purpose
- Declares private helper classes used only while constructing RTL SSA.
- Separates transient build-time metadata from the persistent public structures in `functions.h`, `blocks.h`, `insns.h`, and `accesses.h`.

## Important APIs/Data Structures
- `function_info::bb_phi_info`: per-basic-block phi staging record containing the set of phi registers, predecessor count, phi count, and the flat array of pending inputs.
- `function_info::build_info`: construction-time context carrying current block/EBB, the `last_access` cache, phi-candidate bitmaps, per-block live-out memory values, tweaked RPO numbering, and the definition stack used during dominator traversal.
- Public methods on `build_info`: constructor/destructor plus `current_reg_value`, `current_mem_value`, `record_reg_def`, and `record_mem_def`.

## Control Flow
- This header is declarative, but the structure fields show the intended build sequence:
- initialize global candidate sets and per-block phi metadata,
- walk blocks in dominator order while updating `last_access` and `def_stack`,
- record phi inputs and block live-out values,
- discard all of this transient state once persistent SSA objects are built.

## Dependencies
- Depends on the nested-class relationship inside `function_info`.
- Uses GCC bitmap and vector utilities such as `bitmap_head`, `auto_bitmap`, `auto_sbitmap`, and `auto_vec`.
- References persistent RTL SSA types like `bb_info`, `ebb_info`, `set_info`, `def_info`, and `access_info`.

## Integration Points
- `blocks.cc` is the main consumer; nearly all SSA-construction logic there manipulates `build_info`.
- `internals.inl` supplies the inline method bodies for the methods declared here.

## Risks
- The `last_access` array deliberately stores either defs or temporary same-insn uses depending on construction phase, which is efficient but easy to misuse.
- Correctness relies on `def_stack` and `old_def_stack_limit` staying synchronized across recursive dominator traversal.
- The comments show that some fields are lazily computed or only valid when debug insns exist, so callers must respect those conditional lifetimes.

## Test/Build Signals
- The file exists purely to support builder internals, so its coverage comes from full SSA construction rather than standalone tests.
- Several fields are explicitly described as checking aids or lazily maintained caches, which suggests checking builds are expected to validate this transient layer aggressively.
