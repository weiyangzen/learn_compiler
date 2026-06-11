# Research: sources/bpf-next/arch/sparc/kernel/sun4d_smp.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4d_smp.c`
- Purpose: sun4d SMP backend providing boot sequencing, IPIs, cross-calls, per-CPU profiling timer handling, and CPU LED/status feedback.
- Important symbols: `sun4d_cpu_pre_starting()`, `sun4d_cpu_pre_online()`, `smp4d_boot_cpus()`, `smp4d_boot_one_cpu()`, `sun4d_ipi_interrupt()`, `sun4d_cross_call()`, `smp4d_percpu_timer_interrupt()`, `sun4d_init_smp()`.
- Dependencies: common 32-bit SMP layer (`cpu_callin_map`, `smp_commenced_mask`, `sparc32_ipi_ops`), boot PROM startup, cross-call shared buffer `ccall_info`, and sun4d interrupt generator registers.
- Integration role: installs the sun4d-specific `sparc32_ipi_ops` methods consumed by `smp_32.c` and routes timer interrupts into per-CPU `clock_event_device`s.
- Risks/study: cross-calls are globally serialized and spin on per-CPU completion bytes; startup waits on `current_set[]` and `cpu_callin_map[]`, so ordering bugs here can hard-hang AP boot.
