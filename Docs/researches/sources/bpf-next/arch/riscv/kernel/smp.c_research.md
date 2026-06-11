# Research: sources/bpf-next/arch/riscv/kernel/smp.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/smp.c`
Implements SMP IPI plumbing and several arch SMP hooks. It defines logical IPI types, requests per-CPU IRQs for them, routes events to scheduler/call-function/stop/crash-stop/irq-work/timer/backtrace/kgdb handlers, and tracks hart ID mappings.

Important globals are `__cpuid_to_hartid_map`, `ipi_virq_base`, `nr_ipi`, and `ipi_desc[]`. `riscv_ipi_set_virq_range()` installs handlers over a virq range and immediately enables IPIs on the boot CPU. `smp_send_stop()` and `crash_smp_send_stop()` broadcast stop IPIs and poll for completion with 1-second busy waits. `arch_trigger_cpumask_backtrace()` wraps the generic NMI backtrace infrastructure with a RISC-V IPI sender.

Integration role is the CPU-to-CPU interrupt layer used by scheduling, TLB work, broadcast timers, crash handling, and debugger hooks. Risk points are virq-range initialization ordering and crash-stop timeout behavior.
