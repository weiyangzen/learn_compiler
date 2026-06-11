# Research: sources/bpf-next/arch/arm/mach-hisi/platsmp.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-hisi/platsmp.c`
- Purpose: non-MCPM SMP support for Hi3xxx, HIX5HD2, and HIP01 families.
- Important symbols: `hi3xxx_set/get_cpu_jump()`, `hisi_enable_scu_a9()`, `hi3xxx_smp_prepare_cpus()`, `hi3xxx_boot_secondary()`, `hix5hd2_set_scu_boot_addr()`, `hip01_set_boot_addr()`, `CPU_METHOD_OF_DECLARE(...)`.
- Dependencies/integration/risk: combines several per-family boot protocols in one file; HIX5HD2/HiP01 write startup stubs into fixed physical memory, so wrong addresses or remap state would brick secondary bring-up.
