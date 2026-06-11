# Research: sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.h

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.h`
- Shared header for the Sun VNET common library: ring sizing/constants, per-port TX cookie storage, multicast bookkeeping, queue-hash helpers, `struct vnet_port`, `struct vnet`, and exported common-function prototypes.
- Important symbols: `VNET_TX_RING_SIZE` 512, `VNET_MAXPACKET`, `VNET_MAXTSO`/`VNET_MINTSO`, `VNET_PACKET_SKIP`, `VNET_MAX_TXQS`, `struct vnet_tx_entry`, `struct vnet_port_stats`, `VNET_PORT_TO_NET_DEVICE()`, and `vnet_hashfn()`.
- Integration role: defines the common in-memory ABI used by both `sunvnet.c` and `sunvnet_common.c`; `struct vnet_port` contains VIO state, remote MAC, TX ring cookie cache, NAPI, timers, RX event state, and queue assignment.
- Dependencies: Linux interrupt/netdevice infrastructure plus LDC/VIO types pulled in transitively by users.
- Risks/study notes: per-port TX bookkeeping is large because every ring entry carries a full cookie array sized for max packet fragmentation; the port hash only uses `mac[4] ^ mac[5]`, so collisions are expected and list fallback is normal; most mutation requires external locking/RCU discipline rather than internal encapsulation.
