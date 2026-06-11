# Research: sources/bpf-next/lib/nmi_backtrace.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/nmi_backtrace.c`
Purpose: generic support for cross-CPU NMI backtraces on architectures that define `arch_trigger_cpumask_backtrace`.
Important symbols: global `backtrace_mask` tracks CPUs still expected to respond; `backtrace_flag` serializes one in-flight backtrace; `nmi_trigger_cpumask_backtrace()` drives mask setup, local dump, remote trigger, timeout, and stall handling; `nmi_cpu_backtrace()` prints register/stack state and clears the caller’s CPU bit.
Dependencies: CPU masks, NMI/backtrace helpers, `show_regs`, `dump_stack`, `cpu_in_idle()`, printk CPU synchronization, and the optional module parameter `backtrace_idle`.
Integration role: shared infrastructure between arch-specific “raise NMI” logic and generic stack dumping/reporting.
Risks: best-effort only; remote CPUs may not respond within 10 seconds; idle CPUs are skipped unless `backtrace_idle` is true; reentrancy is partly tolerated only for nested NMI paths, not concurrent global triggers.
Study notes: the key contract is that arch `raise()` receives `backtrace_mask` and may rely on `nmi_cpu_backtrace(NULL)` clearing bits as a side effect.
