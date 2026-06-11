# Research: sources/bpf-next/arch/um/os-Linux/smp.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/smp.c`
Purpose: host pthread-backed CPU thread startup and IPI signal delivery. Important symbols: `uml_curr_cpu()`, `os_start_cpu_thread()`, `os_start_secondary()`, `os_send_ipi()`, `os_local_ipi_enable/disable()`, `os_init_smp()`, `ipi_sig_handler()`. Dependencies: pthreads, `IPI_SIGNAL` from `internal.h`, kernel-side `uml_start_secondary()` and `uml_ipi_handler()`, shared `signals_enabled` state. Integration role: maps guest CPUs to host threads and turns IPIs into real-time signals carrying vector numbers. Risks/study notes: signal-mask restoration across thread startup is delicate; `ipi_sig_handler()` directly manipulates `signals_enabled`, so it must stay consistent with the main signal framework.
