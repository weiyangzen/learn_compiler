# Research: sources/bpf-next/sound/soc/amd/renoir/rn_chip_offset_byte.h

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/renoir/rn_chip_offset_byte.h`
- Purpose: ACP3.1 register map header for Renoir, covering core ACP blocks and WOV/PDM registers.
- Important symbols/config: `ACP_*` offset namespace, especially `ACP_EXTERNAL_INTR_*`, `ACP_WOV_*`, `ACP_CLKMUX_SEL`, `ACP_SCRATCH_REG_*`, `ACPAXI2AXI_ATU_*`.
- Dependencies/integration: the low-level hardware ABI consumed by the Renoir PDM and PCI drivers.
- Risks/study notes: this header omits logic but is the definitive source for validating bit/register selections in the PDM driver.
