# Research: sources/bpf-next/drivers/net/rionet.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/rionet.c`
- Purpose: Ethernet-over-RapidIO network driver using RapidIO message mailboxes and doorbells as the transport.
- Important symbols/configuration: Global per-mport `nets[RIONET_MAX_NETS]`, private runtime `struct rionet_private`, peer tracking `struct rionet_peer`, ring sizing via `CONFIG_RIONET_TX_SIZE`/`CONFIG_RIONET_RX_SIZE`, join/leave doorbells, RX/TX ring handlers, and the `subsys_interface`/`class_interface` hooks for RapidIO device and master-port lifecycle.
- Dependencies: RapidIO core APIs for inbound/outbound messages and doorbells, Linux netdevice/ethernet APIs, reboot notifier, and config-sized TX/RX rings.
- Integration role: Creates one Ethernet netdev per capable RapidIO master port, discovers capable remote peers on the RapidIO bus, tracks active peers via doorbells, and transports Ethernet frames through RapidIO messaging.
- Risks/study notes: Active-peer membership is dynamic and split across a peer list and an `active[destid]` array. Multicast duplicates the same SKB across all active peers by incrementing the SKB refcount. RX assumes fixed `RIO_MAX_MSG_SIZE` messages. Shutdown/remove paths explicitly send leave doorbells and tear down peer resources to avoid stale active entries.
