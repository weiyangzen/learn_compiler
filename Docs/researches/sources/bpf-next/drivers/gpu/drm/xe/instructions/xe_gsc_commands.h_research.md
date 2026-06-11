# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gsc_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gsc_commands.h`
Defines GSCCS-specific instruction headers for HECI packet submission and firmware load. Important symbols are `GSC_OPCODE`, `GSC_CMD_DATA_AND_LEN`, `GSC_HECI_CMD_PKT`, and `GSC_FW_LOAD`; it depends on `xe_instr_defs.h`. Integration role is very focused: batch submission to GSC engines. Study note: comments explain that the command header conflates “data” and “length” fields because current commands do not use both separately.
