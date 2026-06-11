# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/clock-sh4.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/clock-sh4.c`
- Generic SH-4 clock backend with simple `FRQCR` parsing for master, module, bus, and CPU clocks. It uses shared divisor tables and the same `arch_init_clk_ops()` publication model as SH-3.
- Dependencies are the legacy SH clock framework and `FRQCR`. Important difference from SH-3: `pfc_divisors` start at 2, so master clock multiplication semantics differ.
