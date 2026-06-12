# Research: sources/gcc/gcc/rtl-ssa/insns.cc

## Purpose
- Implements instruction-level RTL SSA behavior: ordering, printing, artificial instruction creation, access extraction from RTL, call-clobber handling, and note maintenance.

## Important APIs/Data Structures
- `insn_info` methods implemented here include cost calculation, note management, ordering support, pretty-printing, and list-manipulation helpers.
- `function_info` instruction builders: `append_artificial_insn`, `finish_insn_accesses`, `create_reg_use`, `record_use`, `record_def`, `record_call_clobbers`, and `add_insn_to_block`.
- `lookup_call_clobbers` and `add_reg_unused_notes` support downstream optimization and cleanup.
- `POINT_INCREASE` sets the initial spacing between program points so later insertions often avoid order-tree fallback.

## Control Flow
1. `add_insn_to_block` allocates an `insn_info`, appends it to the function list, derives RTL properties, starts temporary access collection, records uses, restores cached `last_access` state, records defs, records call clobbers, and finalizes sorted access arrays.
2. `record_use` reuses the current dominating value from `build_info`, creating degenerate phis where nondebug cross-EBB register uses require one, while debug uses are allowed to fall back to null if no safe live-in value is provable.
3. `record_def` creates either `set_info` or `clobber_info`, coalescing repeated writes to the same resource within one instruction.
4. `record_call_clobbers` decides between implicit per-ABI call-clobber notes and explicit clobber defs, balancing precision and memory.
5. `add_insn_after`, `replace_nondebug_insn`, and `remove_insn` maintain the mixed debug/nondebug instruction list plus order-node notes when program points tie.

## Dependencies
- Includes `predict.h`, `print-rtl.h`, and `rtl-iter.h` in addition to the core RTL SSA internals.
- Relies on `vec_rtx_properties` and `rtx_obj_reference` scanning to derive use/def summaries from raw RTL.
- Uses ABI and call information through `insn_callee_abi`.

## Integration Points
- Supplies the instruction-building phase invoked from `blocks.cc`.
- Its ordering/list primitives are used later by `changes.cc` for instruction replacement and movement.
- Call-clobber notes created here are summarized at the EBB level by `blocks.h`/`blocks.cc`.

## Risks
- The mixed debug/nondebug list encoding is intentionally compact but nontrivial; insert/remove bugs would break multiple iterators at once.
- Debug-use handling intentionally trades completeness for codegen isolation, so some debug instructions can carry null defs even when a human might expect a value.
- Implicit call-clobber notes optimize memory but can overconstrain motion relative to explicit clobber defs, especially with partial-clobber ABIs.
- Access extraction is tied to `vec_rtx_properties`; any mismatch between those properties and actual RTL semantics would directly corrupt SSA summaries.

## Test/Build Signals
- Extensive pretty-printing and dump support makes this file a major debugging surface when access extraction or ordering goes wrong.
- Numerous checking assertions validate list-link consistency and access expectations during construction.
- Any successful function-level SSA build exercises the `add_insn_to_block` path for every real instruction in reachable blocks.
