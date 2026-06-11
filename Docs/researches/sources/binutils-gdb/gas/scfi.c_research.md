# Research: sources/binutils-gdb/gas/scfi.c

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/scfi.c`
- Purpose: core SCFI engine for synthesizing DWARF CFI from `ginsn` streams when both `TARGET_USE_SCFI` and `TARGET_USE_GINSN` are enabled; otherwise it reports unsupported-target errors.
- Important symbols: `REG_CFA`, `MAX_NUM_SCFI_REGS`, `cfi_regloc`, `scfi_op`, `scfi_state`; `regs[]` models user-visible unwind state, `scratch[]` tracks transient SP copies, `stack_size` and `traceable_p` gate whether CFA/SP reasoning remains valid.
- Main flow: `gen_scfi_ops` symbolically executes one `ginsn`, attaches SCFI ops to that instruction, and mutates state; `forward_flow_scfi_state` propagates state through CFG basic blocks; `backward_flow_scfi_state` inserts `DW_CFA_remember_state` / `DW_CFA_restore_state` at control-flow joins; `scfi_emit_dw2cfi` finally emits pseudo-CFI.
- Dependencies: heavy on `ginsn`/CFG APIs, DWARF op constants from `dw2gencfi.h`, emitter hooks in `scfidw2gen.h`, and `frchain_now->frch_ginsn_data` from subsegment state.
- Integration role: bridges analyzed machine-independent instruction IR into assembler-side `.cfi_*` generation, including function begin/end markers and externally injected `CFI_label` / `CFI_signal_frame`.
- Risks: heuristic-only model rejects or warns on unsupported stack patterns, FP-as-scratch, asymmetrical restores, and divergent CFG states; `scfi_op_add_cfi_restore_state` has an explicit FIXME about insertion order; state equality uses `memcmp` over structs, so layout/initialization discipline matters.
- Study notes: key rules are encoded in `verify_heuristic_traceable_stack_manipulation`, `verify_heuristic_traceable_reg_fp`, and `verify_heuristic_symmetrical_restore_reg`; SP-based and FP-based CFA tracking are treated differently.
