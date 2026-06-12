# Research: sources/gcc/gcc/pair-fusion.h

## Purpose

`pair-fusion.h` defines the target-facing abstraction for GCC’s RTL load/store pair fusion pass. It does not implement the optimization itself; instead it specifies the virtual interface that a backend must provide so the common `pair-fusion.cc` logic can discover candidate accesses, ask target legality/policy questions, and construct the final paired instruction forms.

## Important APIs and Data Structures

- Forward declarations from `namespace rtl_ssa` keep the header lightweight while exposing the RTL SSA types used by the pass API: `def_info`, `insn_info`, `insn_range_info`, and `bb_info`.
- `base_cand` represents one candidate base register choice for a pair:
  - `def`: RTL SSA def of the base register.
  - `from_insn`: `-1` when both candidates already share the base; otherwise identifies the source instruction whose base should be reused.
  - `hazards[2]`: movement barriers for the two candidate instructions.
  - `viable()`: checks whether the hazard interval still permits forming a pair.
- `writeback_type` classifies whether callers are asking only about existing autoincrement opportunities or all writeback opportunities including folded trailing adds.
- `struct pair_fusion` is the virtual base class for target-specific implementations. Key hooks include:
  - `fpsimd_op_p`: classify register-file domain to avoid mixing GPR and FP/SIMD pair formation.
  - `pair_operand_mode_ok_p`: permit/disallow candidate operand modes.
  - `pair_reg_operand_ok_p`: validate the non-memory operand for a paired access.
  - `pair_mem_alias_check_limit`: bound expensive alias disambiguation.
  - `should_handle_writeback`: advertise whether the target wants writeback handling.
  - `pair_mem_ok_with_policy`: apply target profitability/codegen policy to the chosen base memory form.
  - `gen_pair`: construct the final pair RTL pattern.
  - `pair_mem_insn_p`: recognize existing pair instructions and classify them as load/store.
  - `track_loads_p` and `track_stores_p`: optional filters allowing a target to disable one side.
  - `pair_mem_in_range_p`: validate pair displacement range.
  - `destructure_pair`: unpack an existing pair instruction into registers plus memory operand.
  - `gen_promote_writeback_pair`: build a writeback variant of an existing non-writeback pair.
- Nonvirtual public helpers exposed by the base class are implemented in `pair-fusion.cc`: `process_block`, `find_trailing_add`, `get_viable_bases`, `do_alias_analysis`, `try_promote_writeback`, `run`, constructor, and destructor.

## Control Flow

The header implies a template method style design. Backends subclass `pair_fusion`, override the legality/policy/pattern hooks, and then invoke `run()` from a pass wrapper. The common implementation scans RTL SSA blocks, groups accesses, selects base candidates, proves legality through dataflow and alias checks, and then delegates all target-specific decisions back through these virtual methods. When post-RA writeback promotion is enabled, `pair_mem_insn_p`, `destructure_pair`, and `gen_promote_writeback_pair` participate in recognizing and upgrading existing pair instructions.

## Dependencies

- Depends on GCC core RTL types such as `rtx`, `rtx_insn`, `machine_mode`, `poly_int64`, and `vec`, but includes none of their headers directly; the including translation unit must provide those definitions.
- Depends semantically on RTL SSA because nearly every helper and data structure refers to `rtl_ssa::*`.
- Coupled directly to the common implementation in `pair-fusion.cc`, which assumes the target hooks obey the contracts documented by the comments in this header.

## Integration Points

- Backend implementations are the primary integration point. A target can use this interface to specialize paired-load/store formation without reimplementing the general legality engine.
- Pass wrappers elsewhere in GCC will instantiate the subclass and call `run()` at an appropriate point in the RTL pipeline.
- The separation between legality (`pair_operand_mode_ok_p`, `pair_reg_operand_ok_p`, `pair_mem_in_range_p`) and codegen (`gen_pair`, `gen_promote_writeback_pair`) allows targets to share the same analysis engine while differing on instruction forms and policy.

## Risks

- The interface is correctness-sensitive but largely comment-specified. If a backend hook is too permissive, the common pass may form a pair that recognizes incorrectly, violates target addressing constraints, or worsens debug/unwind behavior.
- `pair_mem_alias_check_limit()` exposes a tuning knob that can materially change optimization results and compile-time behavior. Poor tuning can either miss pairs or create pathological compile-time costs.
- `track_loads_p`/`track_stores_p` and writeback hooks can change major behavior branches. Partial implementations must still be internally consistent with `pair_mem_insn_p`, `gen_pair`, and displacement-range rules.
- The interface assumes a target can reliably classify FP/SIMD versus GPR pairing. Misclassification could merge accesses across incompatible register files.

## Test/Build Signals

- The extensive hook comments act as the main contract surface; a backend implementing this API should be validated with target-specific codegen tests rather than unit tests.
- The corresponding implementation uses recognition and RTL SSA verification after calling these hooks, so build-time checking will often expose broken hook behavior as failed assertions or unrecognized patterns.
- Any backend adoption should test:
  - paired load formation,
  - paired store formation,
  - writeback preservation and promotion,
  - range rejection,
  - mixed register-file rejection,
  - debug/unwind sensitive cases.
