# Research: sources/bpf-next/arch/arm/mach-zynq/Kconfig

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/Kconfig`
- Purpose: Kconfig root for Xilinx Zynq-7000 ARM Cortex-A9 support.
- Important symbols/config: selects GIC, global timer, TTC timer, AMBA, SCU/TWD for SMP, pinctrl, and SOC bus.
- Dependencies/integration: `ARCH_MULTI_V7` only.
- Risks/study notes: SMP and PM details live in the machine sources, not here.
