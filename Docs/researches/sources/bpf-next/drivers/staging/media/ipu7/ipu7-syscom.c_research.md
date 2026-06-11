# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.c`
- Purpose: minimal queue-index manipulation helpers for the firmware syscom transport.
- Important symbols: `ipu7_syscom_get_token()` returns the next readable output token or writable input token based on queue indices; `ipu7_syscom_put_token()` advances the matching read/write index; `ipu7_syscom_get_queue_config()` returns the queue-config array located after `syscom_config_s`.
- Dependencies: MMIO `readl/writel`, queue ABI structs from `ipu7_fw_syscom_abi.h`, and the local `ipu7_syscom_context`.
- Integration role: low-level producer/consumer primitive for firmware message passing; higher ISYS FW code likely builds on these helpers.
- Risks: no locking here, so synchronization is expected from the caller/context; queue-full and queue-empty detection depends on one-slot-open ring semantics.
- Study notes: output queues are FW->host readable, input queues are host->FW writable; index MMIO layout is treated as packed ABI via `offsetof`.
