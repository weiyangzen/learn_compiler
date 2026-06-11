# Research: sources/bpf-next/net/can/af_can.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/af_can.c`
- Purpose: PF_CAN core module. It owns protocol registration (`proto_tab`), socket creation (`can_create()`), generic TX (`can_send()`), generic RX fanout/filtering, per-net namespace state, and packet handler registration for Classical CAN, CAN FD, and CAN XL.
- Important symbols/config: `stats_timer` module param enables proc/stat timer work; `rcv_cache` stores `struct receiver`; `proto_tab[CAN_NPROTO]` is RCU-protected protocol dispatch; `can_packet`/`canfd_packet`/`canxl_packet` register `ETH_P_CAN*` ingress handlers; `can_pernet_ops` allocates per-net `rx_alldev_list`, `pkg_stats`, `rcv_lists_stats`.
- RX filtering design: `can_rcv_list_find()` classifies subscriptions into specialized lists (`RX_ERR`, `RX_ALL`, `RX_FIL`, `RX_INV`, `rx_sff[]`, `rx_eff[]`) to reduce hot-path work. `effhash()` compresses 29-bit EFF IDs into a 10-bit bucket index. `can_rx_register()`/`can_rx_unregister()` maintain lists under `net->can.rcvlists_lock` with RCU deletion.
- TX/RX integration: `can_send()` validates frame type/MTU/device state, sets protocol, optionally clones for software loopback when driver lacks `IFF_ECHO`, then calls `dev_queue_xmit()`. RX entrypoints `can_rcv*()` validate skb shape via `can_skb_ext_find()` and `can_is_can*_skb()`, then `can_receive()` fans out to global and per-device subscriber lists.
- Concurrency/lifetime: protocol lookup uses RCU plus module refs (`try_module_get()`/`module_put()`); receiver removal is deferred with `call_rcu()`; module exit waits with `rcu_barrier()`. Per-net teardown removes procfs/timer state before freeing allocations.
- Risks/study notes: hot path assumes correct `can_ml_priv` and skb extensions; malformed skbs are dropped with one-time warnings. `can_rx_unregister()` warns instead of failing hard if entry is missing, reflecting races during socket/device teardown. `BUILD_BUG_ON` in `can_init()` enforces ABI assumptions across `can_frame`, `canfd_frame`, and `canxl_frame`.
