# Research: sources/bpf-next/arch/arm/mach-imx/hotplug.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/hotplug.c`
- Purpose: generic i.MX SMP hotplug shutdown/kill path.
- Important symbols: `imx_cpu_die()`, `imx_cpu_kill()`, use of `imx_set_cpu_arg()` as synchronization flag, `imx_enable_cpu()`, optional `imx_gpcv2_set_core1_pdn_pup_by_software(true)`.
- Dependencies/integration/risk: relies on CPU-argument scratch register semantics defined outside this subset; kill loop waits on side effects from dying CPU, so ordering matters.
