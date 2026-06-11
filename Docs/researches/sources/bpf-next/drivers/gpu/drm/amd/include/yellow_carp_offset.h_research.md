# Research: sources/bpf-next/drivers/gpu/drm/amd/include/yellow_carp_offset.h

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/yellow_carp_offset.h`
- Purpose: Yellow Carp family register base map, broader than Vega files and covering APU/platform blocks like `ACP`, `FCH`, `PCIE`, and multi-channel `UMC`.
- Important symbols/configuration:
  - `MAX_INSTANCE 7`, `MAX_SEGMENT 6`.
  - `IP_BASE_INSTANCE` and `IP_BASE` are both marked `__maybe_unused`.
  - Rich block set: `ACP_BASE`, `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO_BASE`, `DCN_BASE`, `DPCS_BASE`, `DF_BASE`, `FCH_BASE`, `IOHC0_BASE`, `PCIE_BASE`, `VCN_BASE`, etc.
  - Several blocks use multiple actual instances (`CLK_BASE`, `PCIE_BASE`, `SMUIO_BASE`, `UMC_BASE`), unlike mostly-singleton Vega blocks.
- Dependencies:
  - Same implicit kernel macro dependency for `__maybe_unused`.
  - Intended for consumers that understand segment numbering as distinct BAR/MMIO regions.
- Integration role: central source of platform-specific MMIO/register base constants for display, media, memory, IO hub, and system-management blocks on Yellow Carp.
- Risks:
  - Same generic-struct redefinition hazard if mixed with other offset headers.
  - Some logical blocks share segment values (`GC_BASE` and `SDMA0_BASE` overlap visibly), so callers must use the correct block namespace rather than assuming global uniqueness.
  - The file mixes low MMIO-style offsets with large SoC physical-looking bases; consumers must know which bus/translation domain each segment belongs to.
- Study notes:
  - `DCN_BASE` and `DPCS_BASE` are numerically identical, indicating aliasing of the same register space for different functional views.
  - `UMC_BASE` is the clearest example of true multi-instance hardware in this file: two populated instances with separate segment sets.
