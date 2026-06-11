# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7981-infracfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-infracfg.c`
- Purpose: MT7981 infra clock driver with one factor divider, module-local muxes, and three gate banks.
- Important symbols/config: `infra_divs[]` creates `infra_66m_mck`; `infra_muxes[]` select UART/SPI/PWM/PCIe sources; `infra_clks[]` gates timer, PWM, audio, DMA, NFI, MSDC, USB, and PCIe paths.
- Dependencies/integration: All collected in `infracfg_desc` and exposed through `mtk_clk_simple_probe`; relies on topckgen-exported names such as `sysaxi_sel`, `csw_f26m_sel`, `u2u3_sys`.
- Risks: A few parent strings vary subtly (`csw_f26m` vs `csw_f26m_sel`, `sysaxi` vs `sysaxi_sel`), so naming consistency across providers is important.
- Study notes: This file shows the newer MT79xx pattern where infracfg itself owns several secondary muxes rather than only gates.
