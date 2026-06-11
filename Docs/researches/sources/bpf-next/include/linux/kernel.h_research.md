# Research: sources/bpf-next/include/linux/kernel.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kernel.h`
- Purpose: broad umbrella header for core kernel utility types/macros plus scheduler/debug annotations around sleeping, rescheduling, migration, and system state.
- Important symbols/config:
  - reschedule hooks: `might_resched()` variants selected by preemption config and static call/key support.
  - sleep/debug annotations: `might_sleep()`, `cant_sleep()`, `cant_migrate()`, `non_block_start/end()`, `might_fault()`.
  - lifecycle: `do_exit()`, `system_state`, `enum system_states`, `early_boot_irqs_disabled`.
- Dependencies: many generic kernel helper headers, printk, panic, build bugs, static call types, plus byteorder and UAPI kernel defs.
- Integration role: included pervasively as a common denominator for core kernel code.
- Risks:
  - the header itself warns it is an oversized compatibility bucket and should not be gratuitously included from other headers.
  - many macros change behavior drastically under debug/preempt configs, so “no-op in production” assumptions are config-sensitive.
- Study notes: `might_sleep()` deliberately combines lock-debug checking with optional voluntary rescheduling.
