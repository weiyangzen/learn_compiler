# Research: sources/bpf-next/arch/x86/kernel/apic/ipi.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/ipi.c`
- Purpose: common IPI send helpers and shorthand-broadcast policy.
- Important symbols:
  static key `apic_use_ipi_shorthand`;
  boot param `no_ipi_broadcast=`;
  `apic_smt_update()` toggles shorthand mode based on online CPUs and `cpus_booted_once_mask`;
  `apic_send_IPI_allbutself()`, `native_smp_send_reschedule()`, `native_send_call_func_*()`;
  low-level helpers `__default_send_IPI_shortcut()` and `__default_send_IPI_dest_field()`.
- Dependencies: APIC MMIO access, static keys, CPU masks, scheduler/call-function vectors, `io_apic.h` for stats/helpers.
- Integration role: standardizes physical/logical xAPIC IPI delivery used by APIC drivers and generic SMP code.
- Risks/study notes: NMI uses timeout-based ICR-idle waiting to avoid hangs; non-shorthand paths disable local IRQs around multi-write ICR sequences; shorthand optimization deliberately waits until all present CPUs have booted once.
