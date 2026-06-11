# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-peri.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-peri.c`
Purpose: static UniPhier peripheral-clock descriptions for UART, I2C/FI2C, SCS SI, and MCSSI gates. The file is macro-heavy and purely declarative, producing arrays for LD4-style and PRO4-style SoCs. Integration role: `clk-uniphier-core.c` consumes these arrays for `"*-peri-clock"` compatibles. Study note: the main difference between the two arrays is the I2C scheme: LD4 uses a shared `"i2c-common"` gate parent while PRO4 uses separate fast-I2C gates.
