# Research: sources/bpf-next/drivers/net/can/dev/skb.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/skb.c`
Common SKB allocation, validation, and local-echo support for CAN/CAN FD/CAN XL. Important helpers are `alloc_can_skb()`, `alloc_canfd_skb()`, `alloc_canxl_skb()`, `alloc_can_err_skb()`, `can_put_echo_skb()`, `can_get_echo_skb()`, `can_free_echo_skb()`, and `can_dropped_invalid_skb()`. It integrates drivers with PF_CAN expectations by normalizing packet metadata, attaching CAN SKB extensions, and implementing driver-side echo semantics when `IFF_ECHO` is set. Risks/study notes: echo indexing is strictly bounded by `echo_skb_max`, and invalid or non-CAN packets are dropped here before hardware TX.
