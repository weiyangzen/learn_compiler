# Research: sources/bpf-next/arch/x86/kernel/smpboot.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/smpboot.c`
- Purpose: AP bring-up, CPU topology construction, warm-reset vector management, scheduler topology definition, and CPU hotplug dead/online transitions.
- Important symbols/config: `start_secondary()`, `native_kick_ap()`, `do_boot_cpu()`, `set_cpu_sibling_map()`, `build_sched_topology()`, `native_smp_prepare_cpus()`, `native_play_dead()`; `cpu_init_udelay=` early param; large `CONFIG_HOTPLUG_CPU`, `CONFIG_NUMA`, `CONFIG_X86_64` split.
- Dependencies: APIC wakeup methods, real-mode trampoline, microcode load, CPUHP synchronization, NUMA SLIT/node topology, percpu cpumasks, cpuidle/mwait.
- Integration role: this is the main x86 SMP boot/hotplug orchestration layer bridging firmware/APIC reality with scheduler topology and generic CPU hotplug state machines.
- Risks/study notes: many paths are architecture- and vendor-specific; warm-reset vector bookkeeping must stay balanced; topology matching has subtle AMD/Intel SNC/COD logic; hot-unplug must preserve interrupt/vector correctness before APIC soft disable; `mwait_play_dead()` has explicit kexec escape logic.
