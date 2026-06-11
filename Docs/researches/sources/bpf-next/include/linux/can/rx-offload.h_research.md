# Research: sources/bpf-next/include/linux/can/rx-offload.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/rx-offload.h`
Purpose: helper API for CAN RX offload paths using NAPI and timestamp/FIFO/manual queueing. Important symbols are `struct can_rx_offload`, add/remove helpers, IRQ queueing helpers, echo timestamp retrieval helpers, and `can_rx_offload_enable/disable()`. Dependencies are CAN, skb queueing, and NAPI; integration role is an optional driver-side receive acceleration framework. Risk/study note: drivers must match the chosen add mode (timestamp/fifo/manual) with correct mailbox semantics and queue length sizing.
