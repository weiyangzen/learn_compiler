# Research: sources/bpf-next/arch/mips/kernel/smp-cps.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/smp-cps.c`
- Purpose: SMP implementation for MIPS Coherent Processing System (CPS), covering topology discovery, cluster/core/VPE boot, vector allocation, coherency setup, and hotplug/kexec shutdown.
- Important symbols: `mips_cps_build_core_entry()`, `allocate_cps_vecs()`, `setup_cps_vecs()`, `cps_smp_setup()`, `cps_prepare_cpus()`, `boot_core()`, `cps_boot_secondary()`, `cps_init_secondary()`, `cps_cleanup_dead_cpu()`, `register_cps_smp_ops()`, and static `cps_smp_ops`.
- Configuration/platform behavior: depends on presence of CM/GIC/CPC; `CONFIG_HOTPLUG_CPU` and `CONFIG_KEXEC_CORE` enable shutdown paths; `CONFIG_MIPS_MT_FPAFF` updates FPU-affinity masks; 64-bit reset-base support is probed dynamically.
- Dependencies/integration: uses CM/CPC/GCR accessors, UASM-generated BEV vectors, memblock allocation, `mips_cps_cluster_bootcfg` state, generic MIPS SMP IPI helpers, PM power-gating helpers, and Linux CPU hotplug synchronization.
- Risks: large state machine with cross-cluster power-up, coherency domains, VP selection, and async remote boot; cleanup path contains many race mitigations because re-online and sibling shutdown can overlap; resource allocation failure degrades SMP by marking CPUs absent.
- Study notes: this is the most complex MIPS SMP backend here; read it as three layers: topology discovery, reset-vector/bootstrap generation, then per-core/VPE lifecycle management.
