# Research: sources/bpf-next/include/soc/rockchip/rk3588_grf.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/rockchip/rk3588_grf.h`
- Purpose: RK3588 PMUGRF register definitions for DRAM type, bandwidth, channel info, and LPDDR5 mode metadata.
- Important symbols: `RK3588_PMUGRF_OS_REG2/3/4/5/6`, `..._CH_INFO`, `..._LP5_BANK_MODE`, `..._LP5_CKR`.
- Dependencies: requires `BIT()`/`GENMASK()`.
- Integration role: exposes richer memory-topology information than earlier Rockchip parts, likely for DRAM controller, devfreq, or diagnostics code.
- Risks: LPDDR5-specific fields are easy to misuse on non-LPDDR5 systems; callers should gate interpretation on DDR type.
- Study notes: this is the richest of the Rockchip GRF headers and should be read with `rockchip_grf.h` first.
