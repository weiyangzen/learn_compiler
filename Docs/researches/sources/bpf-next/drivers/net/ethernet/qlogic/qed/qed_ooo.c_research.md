# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.c`
- Purpose: manages out-of-order receive buffering as “archipelagos” of per-connection “isles”, plus global free/ready buffer lists and a circular CQE history.
- Important symbols: lookup helpers `qed_ooo_seek_archipelago()` / `qed_ooo_seek_isle()`, lifecycle `qed_ooo_alloc()/setup()/free()`, release helpers for one/all connections, free/ready buffer queue helpers, and mutation helpers `qed_ooo_delete_isles()`, `qed_ooo_add_new_isle()`, `qed_ooo_add_new_buffer()`, `qed_ooo_join_isles()`.
- Dependencies: uses QED context APIs to size per-protocol connection ranges, Linux list primitives, DMA-coherent buffer ownership, and personalities `QED_PCI_ISCSI`, `QED_PCI_NVMETCP`, `QED_PCI_ETH_RDMA`, `QED_PCI_ETH_IWARP`.
- Integration role: protocol-neutral OOO bookkeeping shared by TCP ULPs and iWARP. It tracks reassembly fragments and promotes complete data to a ready queue for later consumption.
- Risks: no locking is visible, so callers must serialize access. `qed_ooo_join_isles()` removes the right isle from the archipelago before validating the left isle; if left-isle lookup somehow fails, topology is already modified. Indexing is derived from low 16 bits of `cid`, so incorrect `cid_base`/protocol selection would misaddress the archipelago array.
- Study notes: “archipelago/isle” is purely a list-modeling convention: one archipelago per connection, ordered isles within it, ordered buffers within each isle. Statistics `cur_isles_number`, `max_isles_number`, and `gen_isles_number` provide lightweight observability.
