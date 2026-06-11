# Research: sources/bpf-next/arch/powerpc/kernel/smp.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/smp.c`
- Purpose: core PowerPC SMP implementation: CPU bring-up/offline, IPI delivery/demux, topology mask construction, NMI IPI flow, and scheduler topology export.
- Important symbols/config: `smp_ops`, `cpu_callin_map`, per-CPU masks (`cpu_sibling_map`, `cpu_l2_cache_map`, `cpu_core_map`, `cpu_coregroup_map`, `cpu_smallcore_map`), `__cpu_up()`, `start_secondary()`, `build_sched_topology()`, `smp_send_nmi_ipi()`, `parse_thread_groups()`. Heavy feature gating via `CONFIG_PPC64`, `CONFIG_HOTPLUG_CPU`, `CONFIG_NMI_IPI`, `CONFIG_PPC_SMP_MUXED_IPI`, `CONFIG_SCHED_SMT`.
- Dependencies: platform hooks in `smp_ops`, device tree CPU/cache/topology properties, PACA on PPC64, generic scheduler/IPI helpers, KVM/XICS special cases, and per-CPU NUMA/cache infrastructure.
- Integration role: central arch SMP glue between firmware/platform CPU control and Linux scheduler/interrupt/hotplug subsystems. Topology masks built here feed scheduler domains and sysfs-visible CPU relationships.
- Risks: many invariants are cross-file and runtime-sensitive: bring-up ordering, `cpu_callin_map` timeouts, hotplug state transitions, cache/coregroup topology correctness, and NMI IPI timeout recovery. Parsing `ibm,thread-groups` trusts property shape more than it validates bounds.
- Study notes: split reading into three areas: IPI handling, topology construction, and lifecycle (`smp_prepare_cpus`/`__cpu_up`/`start_secondary`/hotplug paths). Big-core support is encoded as “small core” thread-group masks layered on top of sibling masks.
