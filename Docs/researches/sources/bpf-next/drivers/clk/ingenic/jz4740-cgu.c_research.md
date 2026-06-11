# Research: sources/bpf-next/drivers/clk/ingenic/jz4740-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4740-cgu.c`
- JZ4740 SoC clock table with one PLL, core bus dividers, multimedia/peripheral clocks, and an OF-only init path via `CLK_OF_DECLARE_DRIVER`; also defines several PLL bit macros that document the hardware register layout even though the generic engine consumes descriptor data.
- Integration is similar to JZ4725B but with slightly different LCD/UHC/UDC topology and separate UART0/UART1 clocks; risks are the custom `clear_to_gate` UDC gate in `CGU_REG_SCR`, reliance on critical flags only for `cclk`/`mclk`, and the fact that PM behavior is delegated to shared `pm.c`.
