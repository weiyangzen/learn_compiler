# Research: sources/bpf-next/drivers/interconnect/imx/Kconfig

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/Kconfig`
- Purpose: Kconfig entry points for i.MX interconnect support and SoC-specific variants.
- Important symbols/configuration: umbrella `INTERCONNECT_IMX` depends on `ARCH_MXC || COMPILE_TEST`; per-SoC symbols `INTERCONNECT_IMX8MM`, `IMX8MN`, `IMX8MQ`, `IMX8MP` each depend on the umbrella symbol.
- Dependencies/integration: gates compilation of the i.MX common driver and per-SoC topology files in the sibling `Makefile`.
- Risks/study notes: no `select` statements for auxiliary subsystems, so required dependencies must come from code or platform configs elsewhere.
