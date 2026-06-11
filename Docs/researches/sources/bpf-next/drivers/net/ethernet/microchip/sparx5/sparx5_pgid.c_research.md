# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pgid.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pgid.c`
- Purpose: simple PGID allocator/mapper for multicast and reserved packet-group IDs.
- Important symbols: `sparx5_pgid_init()` marks all PGIDs free then reserves IDs up through `PGID_CPU`; `sparx5_pgid_alloc_mcast()` allocates from the multicast region; `sparx5_get_pgid()` maps logical PGID enums to hardware indices by offsetting with `n_ports`.
- Dependencies: `sparx5->data->consts->n_pgids/n_ports` and `spx5->pgid_map[]` storage in main driver state.
- Integration role: used by switchdev MDB/flooding code and any logic that needs a hardware destination mask group separate from physical ports.
- Risks: allocator is linear and global; `sparx5_pgid_free()` rejects reserved or already-free IDs but does not validate semantic type beyond that; logical-to-hardware mapping depends on the convention that PGIDs live after port numbers.
- Study notes: the comment says multicast starts at 65 and first 7 are reserved; the actual start index is delegated through `PGID_MCAST_START` plus `sparx5_get_pgid()`.
