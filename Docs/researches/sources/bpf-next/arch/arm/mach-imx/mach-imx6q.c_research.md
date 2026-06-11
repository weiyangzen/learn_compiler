# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx6q.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6q.c`
- Purpose: main DT machine descriptor for i.MX6Q/DL/QP with IRQ init, ENET PHY/PTP setup, AXI QoS tweaks, cpuidle/cpufreq late init, and revision printing.
- Important symbols: `ksz9021rn_phy_fixup()`, `ventana_pciesw_early_fixup()`, `imx6q_1588_init()`, `imx6q_axi_init()`, `imx6q_init_irq()/machine()/late()`, `imx6q_dt_compat`.
- Dependencies/integration/risk: combines many board/SoC quirks; watch the i.MX6QP-vs-i.MX6Q revision reinterpretation and the early PCI bridge GPIO reset fixup.
