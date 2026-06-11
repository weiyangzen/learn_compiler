# Research: sources/bpf-next/include/dt-bindings/clock/px30-cru.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/px30-cru.h`
Purpose: Rockchip PX30 CRU binding constants for clocks and soft resets. Important symbols span PLL/core clocks, special clocks (`SCLK_*`), bus clocks (`ACLK/HCLK/PCLK`), PMU clocks, and a very large `SRST_*` reset namespace. Integration role: DTS uses these IDs with Rockchip CRU/reset controller providers; driver array ordering must match every integer exactly. Risk/study note: this mixes clock IDs and reset IDs in one header, so provider context matters; sparse numbering and split PMU/main domains are worth tracking during driver review.
