# Research: sources/bpf-next/arch/arm/mach-imx/cpu-imx31.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx31.c`
- Purpose: i.MX31/I.MX31L silicon revision detection with printed naming.
- Important symbols: `mx31_cpu_type[]` lookup table, `mx31_read_cpu_rev()`, `mx31_revision()`.
- Dependencies/integration/risk: depends on IIM SREV codes and `imx_print_silicon_rev()`; table-based mapping is easy to audit but must track variant codes accurately.
