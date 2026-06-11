# Research: sources/bpf-next/drivers/net/slip/slip.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/slip/slip.c`
Purpose: Linux SLIP line discipline and netdevice implementation bridging a TTY line to IPv4 packets, with optional CSLIP compression, SLIP6 printable encoding, and “smart” keepalive/outfill behavior.

- Important symbols: `struct net_device **slip_devs`, module param `slip_maxdev`, buffer lifecycle helpers (`sl_alloc_bufs`, `sl_realloc_bufs`, `sl_free_bufs`), TX/RX paths (`sl_xmit`, `sl_encaps`, `slip_transmit`, `slip_receive_buf`, `sl_bump`), line discipline ops `sl_ldisc`, netdev ops `sl_netdev_ops`.
- Configuration gates: `SL_INCLUDE_CSLIP` enables Van Jacobson header compression via `slhc_*`; `CONFIG_SLIP_MODE_SLIP6` swaps escaping to 6-bit printable transport; `CONFIG_SLIP_SMART` adds timers/ioctls for `keepalive`, `outfill`, and lease handling.
- Dependencies: TTY line discipline APIs, netdevice registration/lifecycle, skbuff allocation/injection (`netif_rx`), rtnl serialization, workqueue/timer APIs, and optionally `net/slhc_vj.h`.
- Integration role: creates dynamic `slN` devices on `slip_open()`, binds them to `tty->disc_data`, registers/unregisters a netdevice per active channel, and maps SLIP-encoded frames to `ETH_P_IP` skbs.
- Risks: heavy shared-state concurrency across TTY callbacks, workqueue, timers, and netdevice ops; buffer reallocation while active relies on careful lock/`xchg()` ordering; `slip_exit()` comments acknowledge async hangup teardown is imperfect; driver is IPv4-centric in visible code (`skb->protocol = ETH_P_IP`).
- Study notes: follow state transitions around `slip_open`/`slip_close`/`slip_exit`; inspect how `SLF_*` bits gate parser state and smart timers; note that MTU changes mutate both internal buffer sizing and `dev->mtu`.
