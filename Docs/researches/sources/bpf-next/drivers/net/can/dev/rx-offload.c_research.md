# Research: sources/bpf-next/drivers/net/can/dev/rx-offload.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/rx-offload.c`
Generic receive-offload queueing/NAPI support for CAN controllers that expose timestamped mailboxes or FIFOs. It defines the private SKB control-block timestamp, sorted insertion by wrapping `u32` timestamp comparison, IRQ-side queue staging, and NAPI draining with stats updates. Integration role is reusable infrastructure: hardware drivers provide `mailbox_read()` and mailbox ranges, then use helpers like `can_rx_offload_irq_offload_timestamp()`, `can_rx_offload_irq_finish()`, and `can_rx_offload_get_echo_skb_queue_*()`. Study note: queue length is capped relative to NAPI weight, and overflow causes frame drops while still draining hardware mailboxes.
