# Research: sources/bpf-next/drivers/clk/visconti/Kconfig

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/Kconfig`
Single bool option enabling Toshiba Visconti5 clock controller support. It depends on `ARCH_VISCONTI || COMPILE_TEST` and defaults on for native builds. Integration role: gates the entire Visconti clock/reset subtree.
