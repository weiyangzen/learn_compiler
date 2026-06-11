# Research: sources/bpf-next/arch/s390/kernel/smp.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/smp.c`
- Core s390 SMP implementation: CPU discovery, boot/secondary startup, stop/restart signaling, lowcore allocation, hotplug, emergency stop, and sysfs control for CPU configure/rescan.
- Key state is per-CPU `struct pcpu` in `pcpu_devices`; logical CPU IDs are translated to physical CPU addresses only here. Important globals: `smp_cpu_mtid`, `smp_cpu_mt_shift`, `ipl_pcpu`, `cpu_setup_mask`, `smp_cpu_state_mutex`.
- SIGP helpers (`__pcpu_sigp_relax`, `pcpu_sigp_retry`, `pcpu_stopped`, `pcpu_running`) are the hardware control path. External-call bits (`ec_*`) drive reschedule, stop, call-function, machine-check, and irq_work delivery via `smp_handle_ext_call()`.
- Startup path is `smp_detect_cpus()` -> `smp_prepare_cpus()`/`smp_prepare_boot_cpu()` -> `__cpu_up()` -> `pcpu_alloc_lowcore()`/`pcpu_prepare_secondary()`/`pcpu_start_fn()` -> `smp_start_secondary()`. Hot-unplug path is `__cpu_disable()`/`__cpu_die()`/`cpu_die()`.
- Integrates with SCLP topology/core discovery, lowcore/abs-lowcore handling, scheduler IPIs, crash dump save areas, sysfs CPU attributes, and topology updates.
- Risks/study notes: lowcore lifetime and prefix switching are delicate; many loops busy-wait on SIGP or status bits; several paths assume strict ordering under `smp_cpu_state_mutex` and CPU hotplug locks; SMT handling affects logical numbering and must stay consistent with topology and crash-dump code.
