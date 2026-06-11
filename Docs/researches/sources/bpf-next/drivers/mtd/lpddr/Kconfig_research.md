# Research: sources/bpf-next/drivers/mtd/lpddr/Kconfig

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/lpddr/Kconfig`
- Declares LPDDR-related MTD options: `MTD_LPDDR`, `MTD_QINFO_PROBE`, and `MTD_LPDDR2_NVM`. Important dependency edges are `MTD_QINFO_PROBE -> MTD_LPDDR` and `MTD_LPDDR2_NVM -> MTD && ARM`.
- Integration role is purely build-time selection of PFOW/QINFO-based LPDDR drivers and the LPDDR2-NVM platform driver. The ARM restriction for LPDDR2-NVM is explicit and tied to `writel_relaxed()` usage in the source.
