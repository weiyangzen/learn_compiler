# Research: sources/bpf-next/drivers/scsi/aacraid/rx.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/rx.c`
- Purpose: transport/backend for legacy RX/i960-style controllers, covering interrupt handling, mailbox-based synchronous commands, doorbell notifications, health checks, FIB submission, and adapter bootstrap/restart.
- Important symbols: `aac_rx_intr_producer()`, `aac_rx_intr_message()`, `rx_sync_cmd()`, `aac_rx_notify_adapter()`, `aac_rx_start_adapter()`, `aac_rx_check_health()`, `aac_rx_deliver_producer()`, `aac_rx_deliver_message()`, `aac_rx_select_comm()`, `_aac_rx_init()`, `aac_rx_init()`.
- Dependencies: RX MMIO register macros, common queue/DPC helpers, `aac_init_adapter()`, MSI enable/disable, and global tunables like `startup_timeout`, `aac_msi`, and `aac_commit`.
- Integration role: installs the `a_ops` function table for RX-family boards and provides both supported communication models: producer/consumer queue mode and message queue mode.
- Risks: several long polling loops can stall for seconds or minutes; restart logic has special cases for panic and alternate reset return codes (`0x3803000F`); request IRQ happens inside transport init rather than common code; `aac_rx_deliver_message()` spins on inbound queue availability up to a very large retry count.
- Study notes: the key conceptual split is `AAC_COMM_PRODUCER` versus `AAC_COMM_MESSAGE`; many upper-layer behaviors stay the same, but completion routing and FIB delivery mechanics change completely.
