# Research: sources/binutils-gdb/gas/ginsn.h

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/ginsn.h`
Purpose: type definitions and API for GAS generic instruction IR and control-flow graph structures.

Important symbols/configuration: `enum ginsn_gen_mode`, `_GINSN_TYPES`, operand kinds, flags (`GINSN_F_FUNC_MARKER`, `GINSN_F_INSN_REAL`, `GINSN_F_USER_LABEL`), core structs `ginsn`, `frch_ginsn_data`, `gbb`, `gedge`, `gcfg`, and iteration macros `bb_for_each_insn`, `bb_for_each_edge`, `cfg_for_each_bb`.

Dependencies/integration: depends on `as.h`; references `scfi_opS`/`scfi_stateS`; shared between target backends generating ginsns and passes consuming them.

Risks: semantics of `sym` differ by ginsn type; callers must distinguish instruction-end marker symbols from user-label symbols. CFG correctness depends on target-generated ginsn streams matching control flow exactly.

Study notes: the IR is intentionally simple: at most two sources, one destination, enough for analysis/synthesized CFI rather than full instruction semantics.
