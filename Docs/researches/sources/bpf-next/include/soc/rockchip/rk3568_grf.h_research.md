# Research: sources/bpf-next/include/soc/rockchip/rk3568_grf.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/rockchip/rk3568_grf.h`
- Purpose: RK3568 PMUGRF register definitions for DRAM type and sysreg version metadata.
- Important symbols: `RK3568_PMUGRF_OS_REG2/3`, `..._DRAMTYPE_INFO`, `..._DRAMTYPE_INFO_V3`, `..._SYSREG_VERSION`.
- Dependencies: requires `GENMASK()` availability.
- Integration role: similar to RK3399 but adapted to RK3568 register layout/versioning.
- Risks: two DRAM type fields exist across OS_REG2 and OS_REG3; callers must choose the right one for the firmware/sysreg version in use.
- Study notes: the `V3` suffix hints at format evolution; inspect callers for compatibility branching.
