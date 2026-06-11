# Research: sources/bpf-next/drivers/scsi/csiostor/csio_mb.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_mb.c`
- Purpose: mailbox subsystem implementation for synchronous and asynchronous firmware commands, plus firmware event decoding for mailbox-originated messages like port updates and debug/assertion messages.
- Important symbols/logic: generic helpers `csio_mb_issue()`, `csio_mb_completions()`, `csio_mb_isr_handler()`, `csio_mb_tmo_handler()`, `csio_mb_cancel_all()`; command builders for HELLO/BYE/RESET/PARAMS/PORT/CAPS/INITIALIZE and FCoE-specific commands (VNP, FCF, link, stats); queue-allocation mailbox builders for IQ/EQ offload objects; `csio_mb_fwevt_handler()` updates `hw->pport[]` link/module state from `FW_PORT_CMD`.
- Dependencies: firmware command layout headers, MMIO mailbox registers, timer API, event queue, lnode/rnode headers for FCoE mailbox helpers, WR headers for queue provisioning.
- Integration role: this file is the firmware command transport. Driver bring-up, queue creation, link control, VNP/FCF discovery, stats, and async port status updates all pass through this layer.
- Risks: mailbox ownership/state is very manual: one outstanding `mcurrent`, optional queuing of async requests, two completion styles, and timer-driven forced completion. Bugs here can stall the whole device control plane. Some command builders depend on prior buffer contents when “cascaded.”
- Study notes: understand `csio_mb_issue()` first. It explains immediate polling vs interrupt completion, owner bits, and why many higher-level routines require `hw->lock`.
