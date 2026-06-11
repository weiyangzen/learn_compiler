# Research: sources/bpf-next/include/dt-bindings/power/amlogic,c3-pwrc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/amlogic,c3-pwrc.h`
Purpose: Amlogic C3 power-controller domain IDs. Important symbols: NNA, audio, SD/eMMC/USB/Ethernet, and multimedia blocks like `GE2D`, `CVE`, `GDC_WRAP`, `ISP_TOP`, `MIPI_ISP_WRAP`, `VCODEC`. Dependencies: none. Integration: DTS power-domain specifiers use these IDs. Risks/study: some entries are reserved placeholders (`RESV_SEC`, `RESV0`), so gaps in functional meaning do not imply removable indices.
