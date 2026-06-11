# Research: sources/bpf-next/drivers/clk/rockchip/rst-rk3528.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3528.c`
Purpose: RK3528 reset lookup table for the generic Rockchip soft-reset controller.

- Important symbols: `RK3528_CRU_RESET_OFFSET()`, `rk3528_register_offset[]`, and `rk3528_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rk3528-cru.h` plus `rockchip_register_softrst_lut()`.
- Integration role: publishes the RK3528 reset-controller mapping using hiword-mask writes.
- Risks: very large manual table; comments show some organization by `SOFTRST_CONxx`, but there is no runtime validation that all bound IDs are populated correctly. Holes in the designated array would alias to reset index 0.
- Study notes: the table spans many media, DDR, PCIe, GPU, and security-related reset lines, so it effectively documents subsystem partitioning for the SoC.
