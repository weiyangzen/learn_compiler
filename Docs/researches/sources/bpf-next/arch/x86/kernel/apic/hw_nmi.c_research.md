# Research: sources/bpf-next/arch/x86/kernel/apic/hw_nmi.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/hw_nmi.c`
- Purpose: small APIC-facing support layer for hardware NMI watchdog and NMI-triggered backtraces.
- Important symbols:
  `hw_nmi_get_sample_period()` computes perf/NMI watchdog period from `cpu_khz`;
  `arch_trigger_cpumask_backtrace()` sends `NMI_VECTOR` IPIs via `__apic_send_IPI_mask()`;
  `nmi_cpu_backtrace_handler()` is registered as an early local NMI handler.
- Dependencies: APIC IPI wrappers, NMI core registration APIs, kprobe/NOKPROBE handling.
- Integration role: ties APIC NMI delivery into lockup detection and emergency stack trace collection.
- Risks/study notes: backtrace support is conditional on `arch_trigger_cpumask_backtrace`; correctness depends on APIC NMI broadcast semantics and per-driver `nmi_to_offline_cpu` behavior elsewhere.
