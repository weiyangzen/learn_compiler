# Research: sources/bpf-next/include/soc/imx/cpu.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/imx/cpu.h`
Simple i.MX/Vybrid CPU-type ID definitions and external declaration of `__mxc_cpu_type`. It provides symbolic constants for many SoCs and revisions encoded as integer IDs.

Integration role is SoC identification in common i.MX code. Risk is low, limited to interpretation of virtual IDs like `MXC_CPU_IMX6ULZ`. Study note: this is a pure ID table, not revision logic.
