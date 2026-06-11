# Research: sources/bpf-next/drivers/scsi/qlogicpti.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/qlogicpti.c`
Purpose: full SBUS QLogic ISP host driver for PTI/QLGC/SUNW devices, including firmware download, mailbox protocol, DMA queue management, interrupt-driven completion, SCSI host registration, and Open Firmware platform probing.

Important symbols/configuration: `mbox_param[]` encodes per-mailbox command input/output arity; `qlogicpti_mbox_command()` is the core firmware RPC path; `qlogicpti_reset_hardware()` and `qlogicpti_load_firmware()` perform bring-up; request/response ring handling is in `load_cmd()`, `qlogicpti_queuecommand_lck()`, and `qlogicpti_intr_handler()`; `qpti_template` publishes the host template; OF match table supports `"ptisp"`, `"PTI,ptisp"`, `"QLGC,isp"`, `"SUNW,isp"`; firmware blob is `qlogic/isp1000.bin`.

Dependencies: depends heavily on register/queue definitions in `qlogicpti.h`, Linux DMA API, firmware loader, OF/platform bus APIs, SBUS I/O helpers, and SCSI midlayer queueing/error handling.

Integration role: complete bus driver, unlike `qlogicfas.c` which wraps shared low-level logic. It owns probe/remove, hardware init, queue memory allocation, mailbox programming, IRQ handling, and per-device target configuration.

Risks: many mailbox/hardware waits are polling loops that only log timeouts and often continue; firmware download/reset path is long and stateful, so partial failures matter; `load_cmd()` can build continuation entries across the ring and relies on queue space accounting being correct; `update_can_queue()` is explicitly a workaround and indicates queue accounting fragility; `qlogicpti_abort()` linear-searches `cmd_slots` and assumes the command is still present.

Study notes: read with `qlogicpti.h` open. The main lifecycle is `probe -> map regs/IRQ/queues -> load firmware -> reset/init queues -> scsi_add_host -> queuecommand -> interrupt completion`.
