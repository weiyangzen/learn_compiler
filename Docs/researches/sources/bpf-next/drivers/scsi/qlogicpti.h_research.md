# Research: sources/bpf-next/drivers/scsi/qlogicpti.h

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/qlogicpti.h`
Purpose: hardware/software contract header for the SBUS QLogic ISP driver: register map, mailbox opcodes, queue entry formats, status codes, driver-private state, and ring helpers.

Important symbols/configuration: register offsets like `SBUS_CTRL`, `MBOX0..5`, `HCCTRL`; queue sizing `QLOGICPTI_REQ_QUEUE_LEN`, `RES_QUEUE_LEN`, `QUEUE_ENTRY_LEN`; mailbox result/event constants; wire-format structs `Entry_header`, `Command_Entry`, `Continuation_Entry`, `Marker_Entry`, `Status_Entry`; driver state `struct qlogicpti` containing mapped registers, DMA rings, command slot table, firmware revision fields, target parameters, and PTI status register bits.

Dependencies: consumed directly by `qlogicpti.c`; also encodes ABI-like hardware layout details that must match firmware expectations and DMA descriptors exactly.

Integration role: defines the binary queue/mailbox structures that the C driver writes into coherent DMA memory and that firmware writes back.

Risks: endianness-sensitive struct layouts are handled with `#ifdef __BIG_ENDIAN`; any mismatch here would corrupt firmware communication. `cmd_slots` exists because 32-bit firmware handles cannot store host pointers on large-address systems, so ring index integrity is critical.

Study notes: this is the key file for understanding hardware protocol. The queue-depth comments explain why `host->can_queue` and `host->sg_tablesize` are dynamically linked in the implementation.
