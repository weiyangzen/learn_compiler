# Research: sources/bpf-next/arch/arm/mach-milbeaut/platsmp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-milbeaut/platsmp.c`
- Milbeaut M10V SMP plus suspend implementation. It maps an SMP SRAM region, writes `secondary_startup` addresses per CPU, supports hotplug with `gic_cpu_if_down()` and WFI, and registers standby/mem suspend ops where suspend-to-RAM uses `cpu_suspend()` and a custom `m10v_die()` reset path.
- Dependencies: GIC, MPIDR decoding, `cpu_pm`, `cpu_reset`, and DT compatible `"socionext,milbeaut-smp-sram"`. Risks/study notes: `KERNEL_UNBOOT_FLAG` is the SRAM-side boot protocol marker; PM registration is restricted to machine compatible `"socionext,milbeaut-evb"`.
