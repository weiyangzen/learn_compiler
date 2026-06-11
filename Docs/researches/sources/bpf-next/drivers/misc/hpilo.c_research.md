# Research: sources/bpf-next/drivers/misc/hpilo.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/hpilo.c`
- Purpose: PCI character driver for HP iLO management channels, implementing shared-memory FIFO/descriptor queues, IRQ-driven receive wakeups, and per-channel device files.
- Important symbols/configuration: FIFO helpers (`fifo_enqueue/dequeue`, entry encoding macros from `hpilo.h`), CCB lifecycle (`ilo_ccb_setup/open/verify/close`), file operations (`ilo_read`, `ilo_write`, `ilo_poll`, `ilo_open`, `ilo_close`), and PCI bring-up (`ilo_probe`, BAR mapping, IRQ registration, `cdev` creation).
- Dependencies/integration: tightly coupled to `hpilo.h` layout definitions and device MMIO/shared-memory semantics. It uses Linux PCI, DMA coherent memory, cdev/class infrastructure, and a shared IRQ with device-specific doorbell registers.
- Risks/study notes: concurrency is complex and lock ordering is documented in `hpilo.h`; reset handling marks channels dead and requires userspace reopen; error handling is intentionally nonstandard around `pci_disable_device()` because another function shares the interrupt pin.
