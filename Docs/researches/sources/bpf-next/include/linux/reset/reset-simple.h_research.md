# Research: sources/bpf-next/include/linux/reset/reset-simple.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/reset/reset-simple.h`
Purpose: shared data structure and ops declaration for “simple” MMIO reset controllers. `struct reset_simple_data` packages the spinlock, MMIO base, embedded `reset_controller_dev`, polarity flags, and a minimum reset pulse delay; `reset_simple_ops` is declared externally for driver reuse. Integration role is to reduce boilerplate for reset controllers that are just bit set/clear/status registers. Risk: polarity semantics are split between `active_low` and `status_active_low`, so drivers must understand both assertion and readback conventions.
