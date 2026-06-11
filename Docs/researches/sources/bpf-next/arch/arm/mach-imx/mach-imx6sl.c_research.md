# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx6sl.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6sl.c`
- Purpose: DT machine descriptor for i.MX6SL/i.MX6SLL with FEC clock mux setup and cpuidle/cpufreq late init.
- Important symbols: `imx6sl_fec_init()`, `imx6sl_init_irq()/machine()/late()`, compat list selecting SL vs SLL behavior.
- Dependencies/integration/risk: file multiplexes two related SoCs; late init chooses `imx6sl_cpuidle_init()` for SL and `imx6sx_cpuidle_init()` for SLL.
