# Research: sources/bpf-next/include/dt-bindings/reset/tegra234-reset.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/tegra234-reset.h`
Tegra234/Orin reset IDs for firmware-controlled reset operations. It documents the namespace more explicitly (`@defgroup bpmp_reset_ids`) and defines many subsystem, PCIe, Ethernet (`MGBE*`), UPHY, display, audio, and security resets with unsigned constants; integration is with BPMP-facing DT/reset APIs. Risks/study notes: IDs are sparse with reserved slots, lane-level resets have fine granularity, and comments imply some are sequence controls rather than simple leaf resets.
