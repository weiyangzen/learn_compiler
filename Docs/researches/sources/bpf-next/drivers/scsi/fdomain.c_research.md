# Research: sources/bpf-next/drivers/scsi/fdomain.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fdomain.c`
- Purpose: core PIO SCSI host implementation for Future Domain TMC-16x0/TMC-3260-family adapters. It handles chip identification, register-level command sequencing, interrupt/workqueue processing, data FIFO transfers, abort/reset, and BIOS geometry.
- Important symbols/configuration: `enum chip_type`, `struct fdomain`, `FIFO_COUNT`, `PARITY_MASK`; hardware helpers `fdomain_make_bus_idle()`, `fdomain_identify()`, `fdomain_reset()`, `fdomain_select()`; asynchronous core `fdomain_irq()` plus `fdomain_work()`; host constructor/destructor `fdomain_create()` / `fdomain_destroy()`.
- Dependencies/integration: used by both ISA and PCI front-ends via `fdomain_create()`. It depends on register definitions in `fdomain.h`, SCSI midlayer helpers (`scsi_done`, `scsi_add_host`, sg kmap helpers), and the legacy `struct scsi_pointer` private command state machine.
- Execution model: only one outstanding command (`can_queue = 1`, `fd->cur_cmd`) is tracked. IRQ handler only acknowledges and schedules `fdomain_work()`, where the actual SCSI phase machine advances through arbitration, selection, command, data, status, and message phases.
- Risks/study notes: this is timing-sensitive legacy code with busy waits (`mdelay`), PIO FIFO reads/writes, and chip-specific behavior branches. Throughput and latency are bounded by single-command serialization and workqueue completion. The use of `struct scsi_pointer` phase flags is central; understanding those flags is necessary before modifying the transfer path.
