# Research: sources/bpf-next/include/dt-bindings/power/tegra186-powergate.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/tegra186-powergate.h`
Purpose: Tegra186 power-domain IDs. Important symbols: audio, display variants, ISP/NVDEC/NVJPG/MPE/PCX/SAX/VE/VIC/XUSB blocks, `GPU`, and `MAX`. Dependencies: none. Integration: DTS uses these numeric IDs with Tegra powergate/BPMP-style providers. Risks/study: `GPU` jumps to `43`, so indices are hardware-defined rather than dense logical numbering.
