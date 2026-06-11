# Research: sources/bpf-next/drivers/clk/ingenic/Kconfig

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/Kconfig`
- Build-time menu for Ingenic clock support; defines shared `INGENIC_CGU_COMMON`, per-SoC CGU booleans (`JZ4740` through `X1830`), and `INGENIC_TCU_CLK`, with dependencies on `MIPS || COMPILE_TEST` and `MFD_SYSCON` for TCU.
- Integration is straightforward Kconfig fan-out into common CGU code plus SoC tables; main study notes are that these are mostly built-in `bool` options, defaults track `MACH_*` symbols, and TCU is separately selectable from the main CGU blocks.
