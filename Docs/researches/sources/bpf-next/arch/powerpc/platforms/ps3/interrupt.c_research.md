# Research: sources/bpf-next/arch/powerpc/platforms/ps3/interrupt.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/interrupt.c`
Purpose: PS3 interrupt subsystem over LV1 outlets/plugs/state bitmaps, including virq allocation, system-bus/event/io/vuart/SPE helpers, and the platform `get_irq` implementation. Important symbols are `struct ps3_private`, `ps3_irq_plug_setup()`, `ps3_event_receive_port_setup()`, `ps3_get_irq()`, and `ps3_init_IRQ()`.

Dependencies/integration: depends on LV1 interrupt-control calls, per-CPU status/mask bitmaps, Linux irqdomain/irqchip infrastructure, and SMP IPI registration. Risks include the constrained plug-number scheme (`<=63`), reliance on bitmap layout/address rules required by firmware, and several teardown paths that intentionally defer some cleanup for kexec/interrupt-context reasons.
