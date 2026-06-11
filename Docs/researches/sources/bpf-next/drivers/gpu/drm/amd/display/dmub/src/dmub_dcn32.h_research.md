# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.h`
- Purpose: DCN3.2 register inventory, typed register-table structs, and exported hardware function declarations.
- Important symbols/configuration: expands the DCN31 model with region6, scratch16-23, `GPINT_DATAIN0`, `DMCUB_REGION3_TMR_AXI_SPACE`, inbox0 ACK support, and subVP save APIs. Unlike DCN31, register tables are mutable structs because offsets are initialized from runtime `dc_context`.
- Dependencies/integration/risk/study notes: this header is the contract that lets `dmub_srv.c` attach DCN32-specific features such as system-memory mode and reg-offset initialization. Study note: the mutable `regs_dcn32` design marks the shift from fixed segment constants to per-context register-offset arrays.
