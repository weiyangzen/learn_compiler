# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7986-infracfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-infracfg.c`
- Purpose: MT7986 infra controller driver with one fixed divider, module muxes, and gate banks.
- Important symbols/config: `infra_divs[]` makes `infra_sysaxi_d2`; `infra_muxes[]` select UART/SPI/PWM/PCIe sources; `infra_clks[]` gates DMA, EIP97, audio, SEJ/TRNG, NFI/SPI, MSDC, USB, and PCIe clocks.
- Dependencies/integration: Exposed through `infra_desc` and `mtk_clk_simple_probe`; depends on top-level clocks like `sysaxi_sel`, `eip_b_sel`, `u2u3_sys_sel`.
- Risks: Parent naming flips between selected clocks and factored clocks (`i2c_sel` vs `infra_sysaxi_d2`); follow the exact string, not the domain name. No reset descriptor here unlike MT7988.
- Study notes: Compare against MT7981 infracfg to see how MT7986 adds crypto and richer USB/MSDC routing.
