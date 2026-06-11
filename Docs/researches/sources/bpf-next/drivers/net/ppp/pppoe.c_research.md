# Research: sources/bpf-next/drivers/net/ppp/pppoe.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/ppp/pppoe.c`
- Purpose: PPPoE session/discovery socket implementation for `PF_PPPOX`/`PX_PROTO_OE`, including socket lifecycle, Ethernet packet RX/TX, per-net session lookup, and `/proc/net/pppoe` reporting.
- Important symbols/configuration: `PPPOE_HASH_BITS/SIZE`, per-net `struct pppoe_net`, tuple matching via `(sid, remote MAC, ifindex)`, packet handlers `pppoe_rcv` and `pppoe_disc_rcv`, socket ops `pppoe_ops`, channel ops `pppoe_chan_ops`, module init via `register_pppox_proto`, `dev_add_pack`, and netdevice notifier registration.
- Dependencies: PPP generic channel APIs (`ppp_register_net_channel`, `ppp_input`, `pppox_unbind_sock`), packet layer (`struct packet_type` for `ETH_P_PPP_SES` and `ETH_P_PPP_DISC`), net namespaces/pernet ops, RCU and spinlocks, procfs/seq_file, and device references via `dev_get_by_name`/`dev_put`.
- Integration role: Sits above the generic PPPoX family in `pppox.c`; userspace creates/connects PPPoE sockets, this file binds them to a netdevice and session tuple, receives PPPoE frames from Ethernet, and exposes a PPP channel for the PPP core.
- Risks/study notes: Concurrency is the main complexity: lookup tables are RCU-walked but mutated under `hash_lock`, and device teardown deliberately drops/reacquires locks in `pppoe_flush_dev`. `pppoe_disc_rcv` only handles PADT and schedules deferred unbind work. TX paths intentionally ignore `dev_queue_xmit()` result and free/drop SKBs themselves. `pppoe_ops.ioctl` points to generic `pppox_ioctl`, while protocol-specific ioctls are reached through `pppoe_proto.ioctl`.
