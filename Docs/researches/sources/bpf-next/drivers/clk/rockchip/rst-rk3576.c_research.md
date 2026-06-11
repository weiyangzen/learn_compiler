# Research: sources/bpf-next/drivers/clk/rockchip/rst-rk3576.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3576.c`
Purpose: RK3576 multi-domain reset mapping for the generic soft-reset controller.

- Important symbols: macros for the main CRU plus `PHP`, `SECURENS`, and `PMU1` CRUs; `rk3576_register_offset[]`; `rk3576_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rk3576-cru.h` and `rockchip_register_softrst_lut()`.
- Integration role: exposes a large, cross-domain reset space covering audio, bus, DDR, NPU, storage, display, GPU, and PMU-side PHY blocks.
- Risks: the table is dense and hardware-specific; comments such as subsystem grouping are the only guardrails. Mis-encoded bank bases would be hard to diagnose because the generic reset layer only sees flattened indices.
- Study notes: this mapping shows how much logic moved into auxiliary CRUs on RK3576, especially around PHY/PMU-side display and USB blocks.
