# Research: sources/bpf-next/include/dt-bindings/power/nvidia,tegra264-bpmp.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/nvidia,tegra264-bpmp.h`
Purpose: Tegra264 BPMP-managed power-domain IDs. Important symbols: display, audio, XUSB subdomains, four MGBE blocks, VI/VIC/ISP/PVA/GPU. Dependencies: none. Integration: DTS uses these IDs in BPMP power-domain phandles. Risks/study: numbering begins at 1 and reserved holes are documented; that reservation is part of the ABI.
