# Research: sources/bpf-next/include/dt-bindings/reset/tegra194-reset.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/tegra194-reset.h`
Tegra194 reset identifier table, similar in role to Tegra186 but updated for T194 blocks such as DLA, PVA, CVNAS, more PCIe/UPHY lanes, and multiple reserved holes (`RSVD_*`). Dependencies are only preprocessor-level, but integration is with firmware/BPMP reset APIs and DTS. Study note: the non-contiguous numbering and reserved IDs strongly suggest externally fixed ABI, not a source-generated enum.
