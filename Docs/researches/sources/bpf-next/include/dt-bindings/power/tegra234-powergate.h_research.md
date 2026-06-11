# Research: sources/bpf-next/include/dt-bindings/power/tegra234-powergate.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/tegra234-powergate.h`
Purpose: Tegra234 power-domain IDs. Important symbols: OFA, audio, display, many PCIe/XUSB/MGBE blocks, ISP/NVDEC/NVJPG/NVENC/VI/VIC/PVA/DLA/CV/GPU. Dependencies: none. Integration: DTS uses these unsigned IDs for power-domain attachment. Risks/study: values carry `U` suffixes, reinforcing that they are fixed ABI constants, not flags.
