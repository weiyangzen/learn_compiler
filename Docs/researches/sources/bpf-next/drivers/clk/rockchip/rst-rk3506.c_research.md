# Research: sources/bpf-next/drivers/clk/rockchip/rst-rk3506.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3506.c`
Purpose: RK3506 reset-controller lookup table mapping DT reset IDs to CRU soft-reset bit positions.

- Important symbols: `RK3506_CRU_RESET_OFFSET()` encodes `[id] = reg * 16 + bit`; `rk3506_register_offset[]` is the mapping; `rk3506_rst_init()` registers it through `rockchip_register_softrst_lut()`.
- Dependencies: DT reset ID definitions from `dt-bindings/reset/rockchip,rk3506-cru.h` and generic soft-reset support from `softrst.c`.
- Integration role: bridges the SoC-specific reset namespace to the generic Rockchip reset controller.
- Risks: this table is hand-maintained and sparse-looking; any mismatch with DT bindings or TRM bit numbering will reset the wrong block. Because uninitialized designated-array holes default to zero, correctness assumes the ID space and initializers are aligned safely.
- Study notes: unlike newer multi-CRU SoCs, this file only maps one CRU reset space rooted at `RK3506_SOFTRST_CON(0)`.
