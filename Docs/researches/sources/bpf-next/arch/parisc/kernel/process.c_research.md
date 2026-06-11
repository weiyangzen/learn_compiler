# Research: sources/bpf-next/arch/parisc/kernel/process.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/process.c`
- Purpose/integration: Architecture process/power/idle glue for reboot, power-off, CPU-idle-dead, thread cloning, and blocked-task unwind support. This is the bridge between generic task lifecycle code and PA-RISC firmware/PDC behavior.
- Key symbols/deps/risks/study notes: `machine_restart()`, `machine_power_off()`, `arch_cpu_idle_dead()`, `arch_cpu_idle()`, `copy_thread()`, `__get_wchan()` depend on PDC helpers, cache/TLB flushers, unwind code, and clone args. `copy_thread()` has distinct kernel-thread vs user-thread setup and manually seeds `ksp`, `kpc`, TLS, and function argument registers; study the 32/64-bit function-pointer handling and note that user-thread setup appears intentionally partial, relying on surrounding fork/clone state.
