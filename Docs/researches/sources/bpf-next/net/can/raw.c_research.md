# Research: sources/bpf-next/net/can/raw.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/can/raw.c`
- Purpose: implements `CAN_RAW` sockets for PF_CAN, including bind/filter registration, send/receive paths, sockopts, CAN FD/XL handling, and device notifier reactions.
- Important symbols and deps: `struct raw_sock` stores bind state, filters, error mask, CAN XL VCID options, and per-CPU dedup state; hot-path functions are `raw_rcv()`, `raw_sendmsg()`, `raw_recvmsg()`, `raw_setsockopt()`, `raw_bind()`. It integrates with CAN core via `can_rx_register()`, `can_send()`, skb CAN extension helpers, and netdevice notifier callbacks.
- Integration, risks, study notes: receive dedup for multi-filter matches relies on per-CPU `uniqframe` state and optional `join_filters`; bind/filter updates re-register handlers under RTNL+socket lock; CAN XL support includes VCID filtering/rewriting. Study the option matrix (`CAN_RAW_FILTER`, `ERR_FILTER`, loopback, own-msgs, FD/XL, VCID, join-filters) and the unregister path in `raw_notify()`/`raw_release()` for lifetime correctness.
