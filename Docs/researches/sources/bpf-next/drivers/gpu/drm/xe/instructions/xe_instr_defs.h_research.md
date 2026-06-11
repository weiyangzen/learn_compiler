# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_instr_defs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_instr_defs.h`
Provides the generic instruction-header field definitions shared by all xe command-encoding headers. Important symbols are `XE_INSTR_CMD_TYPE`, command-type presets (`XE_INSTR_MI`, `XE_INSTR_GSC`, etc.), `XE_INSTR_LEN_MASK`, and `XE_INSTR_NUM_DW(x)`. This is the base bitfield vocabulary for all later instruction headers; risk is low but any mistake here corrupts every derived packet macro.
