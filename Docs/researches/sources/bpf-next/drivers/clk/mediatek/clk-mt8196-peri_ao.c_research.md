# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-peri_ao.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-peri_ao.c`
- Purpose: MT8196 always-on peripheral clock provider for UART, PWM, SPI, flash interface, AP DMA, and MSDC1/2 buses.
- Key symbols/config: three gate banks, one HWV bank for SPI roots, and parent names tied to topckgen outputs such as `uart`, `spi*_b`, `pwm`, `sflash`, and `msdc30_*`.
- Integration/deps/risks: OF compatible `mediatek,mt8196-pericfg-ao` with `mtk_clk_simple_probe`. This file is a good map of how top-level mux outputs feed AO peripherals; string-level parent mismatches would be immediately visible here.
