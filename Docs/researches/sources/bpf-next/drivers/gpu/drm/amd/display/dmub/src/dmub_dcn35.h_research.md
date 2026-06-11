# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.h`
- Purpose: DCN3.5 register/field inventory and function declarations.
- Important symbols/configuration: extends DCN32 with `DMU_CLK_CNTL` and its `LONO_*_GATE_DISABLE` fields; declares pre-OS info and power-up helpers in addition to the standard mailbox/GPINT/boot APIs.
- Dependencies/integration/risk/study notes: central schema for DCN35, DCN351, and DCN36 register access. Risk is interface sprawl: many later ASICs reuse these declarations, so any field-list change affects multiple generations.
