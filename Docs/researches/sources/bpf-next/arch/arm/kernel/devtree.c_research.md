# Research: sources/bpf-next/arch/arm/kernel/devtree.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/devtree.c`
Purpose: device-tree-based machine selection and CPU-map/SMP-method setup. Important symbols/config: `__cpu_method_of_table`, `set_smp_ops_by_method()`, `arm_dt_init_cpu_maps()`, `arch_match_cpu_phys_id()`, `arch_get_next_mach()`, and `setup_machine_fdt()`. Dependencies/integration: ties DT compatible matching to `machine_desc`, early DT scanning, SMP ops selection, and logical CPU map construction. Risks/study: CPU-map build is strict about MPIDR uniqueness and boot CPU presence; otherwise it falls back to defaults.
