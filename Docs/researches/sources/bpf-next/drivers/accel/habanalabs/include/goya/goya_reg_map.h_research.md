# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_reg_map.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_reg_map.h`
- Purpose: aliases PSOC scratchpad/global configuration registers into semantic firmware-driver mailbox names.
- Important symbols: `mmCPU_*`, `mmUPD_*`, version offsets, boot error/status registers, and command/status scratchpads.
- Dependencies/integration: depends on lower-level register definitions like `mmPSOC_GLOBAL_CONF_SCRATCHPAD_*`; used to decouple driver logic from raw scratchpad numbers.
- Risks/study notes: pure macro remapping means alias correctness is only as good as the underlying generated register map; overlapping reuse would be invisible here.
