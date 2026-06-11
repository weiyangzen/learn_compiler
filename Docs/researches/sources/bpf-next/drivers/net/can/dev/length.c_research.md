# Research: sources/bpf-next/drivers/net/can/dev/length.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/length.c`
Small helper module for DLC/length conversions and queue-length accounting. `can_fd_dlc2len()` and `can_fd_len2dlc()` implement the standard CAN FD DLC tables, while `can_skb_get_frame_len()` estimates on-wire frame size in bytes for BQL-style accounting. Integration is broad but mechanical: TX paths and helpers can use these conversions without duplicating tables. Study note: `can_skb_get_frame_len()` intentionally ignores bit stuffing and treats RTR/classical frames differently from CAN FD payload sizing.
