# Research: sources/binutils-gdb/gdb/arch/arm.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm.c`
- Purpose: generic ARM shared helpers for Thumb sizing, condition evaluation, IT-state advancement, control-flow-change detection, shifted-operand decoding, and target-description creation.
- Important symbols: `thumb_insn_size`, `condition_true`, `thumb_advance_itstate`, `{arm,thumb,thumb2}_instruction_changes_pc`, `shifted_reg_val`, `arm_create_target_description`, `arm_create_mprofile_target_description`.
- Dependencies/integration: instruction helpers feed `arm-get-next-pcs.c`; target-description builders compose generated ARM/VFP/M-profile features.
- Risks: several helpers `error()` on architecturally invalid encodings rather than returning “unknown”; target-description builders depend on exact feature ordering and limited enumerated FP/M-profile variants.
- Study notes: this file is both decoder utility library and descriptor factory, so it is more foundational than its name suggests.
