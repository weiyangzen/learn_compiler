# Research: sources/bpf-next/arch/arm/mach-imx/platsmp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/platsmp.c`
- SMP bring-up code for i.MX and LS1021A families. It maps the SCU (`imx_scu_map_io()`), enables it, computes CPU count, programs jump vectors through `imx_set_cpu_jump()`, and provides `smp_operations` for i.MX, i.MX7, and LS1021A.
- Dependencies: SCU helpers, CP15 access, device tree CPU enumeration, and `common.h`/`hardware.h` routines such as `imx_enable_cpu()`. Risks/study notes: i.MX7 cannot query SCU core count so it trusts DT; LS1021A uses a scratch register boot protocol; `BUG_ON(!dcfg_base)` makes early boot brittle if DT mapping fails.
