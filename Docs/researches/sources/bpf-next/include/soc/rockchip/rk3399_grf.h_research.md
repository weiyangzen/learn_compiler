# Research: sources/bpf-next/include/soc/rockchip/rk3399_grf.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/rockchip/rk3399_grf.h`
- Purpose: RK3399 PMU GRF register offsets and bitfields relevant to DDR type/bandwidth metadata.
- Important symbols: `RK3399_PMUGRF_OS_REG2`, `..._DDRTYPE`, `..._BW_CH0`, `..._BW_CH1`.
- Dependencies: expects `GENMASK()` in scope.
- Integration role: board/DRAM/system drivers can inspect boot firmware-populated GRF fields instead of rediscovering memory configuration.
- Risks: narrow scope and raw masks only; callers must know the register is PMUGRF, not general GRF, and interpret channel fields correctly.
- Study notes: pair with `rockchip_grf.h` for the DDR type enum values.
