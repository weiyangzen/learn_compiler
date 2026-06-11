# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7786.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7786.c`
- SH7786 clock backend is close to SH7785 but changes PLL multiplier logic based on `sh_mv.mv_mode_pins()`, simplifies DIV4 inventory, and exposes MSTP gates for more SSI/I2C/TMU/PCIe/Ether/USB-style blocks.
- Integration remains lookup-driven. Risk is dependence on the machine-vector callback `sh_mv.mv_mode_pins()`; if board code does not provide it correctly, the entire clock tree is mis-scaled.
