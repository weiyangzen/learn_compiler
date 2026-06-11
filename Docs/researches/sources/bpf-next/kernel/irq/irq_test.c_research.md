# Research: sources/bpf-next/kernel/irq/irq_test.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/irq_test.c`
KUnit coverage for IRQ core state transitions: sets up a `fake_irq_chip`, allocates test IRQs, and checks disable-depth behavior, freeing/re-requesting disabled IRQs, managed-shutdown restart semantics, and CPU hotplug interactions for managed affinities. Dependencies are KUnit, CPU hotplug helpers, and internal IRQ APIs like `irq_shutdown_and_deactivate()` and `irq_activate()`. Study note: these tests document expected invariants for `desc->depth`, activation/startup bits, and managed IRQ recovery paths.
