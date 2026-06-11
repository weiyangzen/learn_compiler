# Research: sources/bpf-next/drivers/net/can/peak_canfd/peak_canfd_user.h

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/peak_canfd/peak_canfd_user.h`
Purpose: private interface between the generic PEAK uCAN layer and concrete transports. Important symbols are `struct peak_canfd_priv`, holding CAN/netdev state, error counters, command buffer plumbing, and backend callback vectors, plus the exported allocator and Rx-list handlers. Integration role: this is the transport ABI consumed by `peak_pciefd_main.c`. Risk/study note: the callback contract (`pre_cmd/write_cmd/post_cmd`, `alloc_tx_msg/write_tx_msg`) is the key abstraction boundary.
