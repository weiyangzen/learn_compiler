# Research: sources/bpf-next/drivers/net/xen-netback/common.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/xen-netback/common.h`
- Purpose: Shared internal definitions for Xen netback: queue state, pending TX bookkeeping, RX metadata, hash configuration/cache, backend/device structures, and internal API declarations.
- Important symbols: `struct xenvif_queue`, `struct xenvif`, `struct pending_tx_info`, `MAX_PENDING_REQS`, `MAX_XEN_SKB_FRAGS`, hash structs (`xenvif_hash`, `xenvif_hash_cache_entry`), and many internal function prototypes.
- Dependencies/integration: Pulls Xen frontend/back-ring/grant-table headers and Linux net/core headers. `hash.c` operates directly on `struct xenvif_hash` defined here.
- Risks: The queue object is highly stateful, mixing IRQ/NAPI/kthread/RX/TX/grant-copy state. Many array sizes are ring-size derived and must match Xen ABI constants.
- Study notes: For subset-A, this header is mainly the context needed to read `hash.c`: hash state lives under `vif->hash`, including a small RCU-protected cache and double-buffered queue mapping tables.
