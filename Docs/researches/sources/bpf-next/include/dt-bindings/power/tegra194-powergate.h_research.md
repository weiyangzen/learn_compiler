# Research: sources/bpf-next/include/dt-bindings/power/tegra194-powergate.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/tegra194-powergate.h`
Purpose: Tegra194 power-domain IDs. Important symbols: display, media, XUSB, multiple PCIe controllers, PVA/DLA/CV, GPU, and `MAX`. Dependencies: none. Integration: DTS power-domain references use these IDs. Risks/study: `MAX` equals the highest used ID, not count; there is also a numbering hole at `20`.
