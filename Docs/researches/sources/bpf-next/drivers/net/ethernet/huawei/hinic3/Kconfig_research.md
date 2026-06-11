# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/Kconfig

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/Kconfig`
- Purpose: build-time configuration entry for the newer `hinic3` driver.
- Important symbols/configuration: `config HINIC3` is a tristate, depends on little-endian CPUs, `X86 || ARM64 || COMPILE_TEST`, `PCI_MSI`, and `64BIT`, and selects `AUXILIARY_BUS`, `DIMLIB`, and `PAGE_POOL`.
- Dependencies: the explicit `!CPU_BIG_ENDIAN` dependency is important because the comment says HW/management structures are little-endian and not yet converted.
- Integration role: gates compilation of the full `hinic3` object list and documents the platform assumptions for the 3rd-gen driver.
- Risks: portability is intentionally restricted; endian handling is incomplete by design, so any future arch expansion needs real byte-order work.
- Study notes: compare this with the legacy `hinic` code paths: `hinic3` is clearly a distinct driver, not an incremental patch on the old one.
