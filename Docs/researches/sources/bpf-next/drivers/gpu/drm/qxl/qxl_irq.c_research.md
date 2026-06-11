# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_irq.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_irq.c`
- IRQ handler and setup for QXL shared-RAM interrupt delivery.
- Important symbols: `qxl_irq_handler()` clears `ram_header->int_pending`, updates atomic counters, wakes waiters, schedules GC, and kicks client-monitor-config work; `qxl_irq_init()` installs the shared PCI IRQ and initializes wait queues/work.
- Dependencies: PCI IRQ API, RAM header ABI, display config worker in `qxl_display.c`.
- Integration role: completion path for command processing, cursor events, async I/O commands, and hotplug-style monitor topology changes.
- Risks/study notes: interrupt acknowledgement is partly RAM-based and partly via `QXL_IO_UPDATE_IRQ`; if host/device state desynchronizes, waits in command paths can hang behind missing IRQ progress.
