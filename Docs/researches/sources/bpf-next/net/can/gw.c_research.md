# Research: sources/bpf-next/net/can/gw.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/gw.c`
- Purpose: netlink-configured CAN gateway/router/bridge (`can-gw`). It registers routing jobs that match incoming CAN/CAN FD frames, optionally modify them, recompute checksums, and retransmit to another CAN device.
- Important symbols/config: `max_hops` module param bounds routing loops; `struct cf_mod` precomputes modification functions and checksum recipes; `struct cgw_job` stores counters, source/destination devices, filter, per-job hop limit, flags, and RCU-managed `cf_mod`.
- Hot path: `can_can_gw_rcv()` is the receive callback registered via `can_rx_register()`. It enforces CAN/CAN FD mode, reads `can_skb_ext`, drops over-hop or down-device traffic, clones/copies the skb, increments `can_gw_hops`, applies queued mod functions, optionally updates CRC8/XOR checksum bytes, then transmits via `can_send()`.
- Netlink control plane: `cgw_parse_attr()` parses `RTM_NEWROUTE/DELROUTE/GETROUTE` attributes using `cgw_policy`, building `cf_mod` and `can_can_gw` parameters. `cgw_create_job()` installs or updates jobs; `cgw_remove_job()` removes one or all; `cgw_dump_jobs()` serializes active jobs through `cgw_put_job()`.
- Frame modification model: separate AND/OR/XOR/SET operators exist for Classic CAN and CAN FD. For Classic CAN, DLC handling uses `mod_*_ccdlc()` to preserve `len8_dlc` semantics. Checksum handlers are specialized into relative/forward/reverse variants at parse time to minimize per-frame branching.
- Integration/deps: uses PF_CAN filter registration, skb CAN extensions, rtnetlink handlers, per-net `net->can.cgw_list`, and device notifier cleanup on `NETDEV_UNREGISTER`.
- Risks/study notes: direct `u64` data casts and in-place frame edits depend on CAN frame layout/alignment. UID-based updates replace `cf_mod` under RCU only if interfaces/filter match. Misconfiguration protection is largely runtime-drop based (`deleted_frames`, `dropped_frames`) rather than proactive rejection.
