# Research: sources/bpf-next/arch/arm/mach-imx/pm-imx5.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/pm-imx5.c`
- Main PM implementation for i.MX51/i.MX53. It configures low-power modes (`mx5_cpu_lp_set()`), provides suspend and idle hooks, allocates OCRAM for suspend code, builds `struct imx5_cpu_suspend_info`, copies `imx53_suspend` there with `fncpy()`, and registers suspend ops.
- Dependencies: clocks, `gen_pool` OCRAM allocation, cpuidle, low-level assembly in `suspend-imx53.S`, and PM-related registers in CCM/Cortex/GPC/M4IF/IOMUXC. Risks/study notes: `struct imx5_cpu_suspend_info` layout is an ABI with assembly and must stay synchronized; failure paths only partially unwind mapped state; i.MX53 gets special DDR IO handling through `imx53_suspend_io_config`.
