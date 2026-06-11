# Research: sources/bpf-next/drivers/media/dvb-core/dvb_net.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvb_net.c`
Purpose: DVB network interface layer. It exposes `/dev/dvb/.../net*` ioctls to create/remove pseudo-netdevices that decapsulate DVB MPE or ULE traffic into Ethernet frames.

Important symbols/configuration:
- `struct dvb_net_priv`: per-netdev feed/filter handles, multicast state, ULE decoder state, work items, mutex.
- Feed modes: `DVB_NET_FEEDTYPE_MPE` vs `DVB_NET_FEEDTYPE_ULE`.
- RX modes: `RX_MODE_UNI`, `RX_MODE_MULTI`, `RX_MODE_ALL_MULTI`, `RX_MODE_PROMISC`.
- ULE decoder helpers: `reset_ule()`, `handle_one_ule_extension()`, `handle_ule_extensions()`, `dvb_net_ule_*()` pipeline.
- Netdevice ops: open/stop, dummy transmit, multicast list updates, MAC changes.
- Device lifecycle: `dvb_net_init()`, `dvb_net_release()` plus ioctl-driven `NET_ADD_IF`, `NET_GET_IF`, `NET_REMOVE_IF`.

Dependencies:
- Demux feed/filter allocation through `struct dmx_demux`.
- Linux netdev core (`alloc_netdev`, `register_netdev`, `netif_rx`, `eth_header` helpers).
- CRC32 for ULE verification.
- `dvbdev` for userspace control node registration.

Integration role:
- Converts broadcast MPEG transport payloads into host-visible network interfaces, using section feeds for MPE and TS feeds for ULE.
- Reconfigures demux filters when multicast/promiscuous state changes via workqueue-based restart.

Risks:
- ULE decoder is stateful across TS cells; continuity/PUSI/pointer-field handling is complex and easy to desynchronize.
- Feed restarts race with netdev state changes, so workqueues and `priv->mutex` are essential.
- `dvb_net_remove_if()` refuses removal while interface is in use, but removal sequencing also depends on module refcounting in ioctl paths.
- MPE path assumes one complete section per callback, matching demux API behavior.

Study notes:
- The ULE path is the most complex part; start from `dvb_net_ts_callback()` into `dvb_net_ule()`.
- MPE filtering encodes MAC address bytes into section filter offsets, so multicast mode translates into extra section filters.
- TX is intentionally sink-only: packets are dropped immediately; this is a receive decapsulation interface.
