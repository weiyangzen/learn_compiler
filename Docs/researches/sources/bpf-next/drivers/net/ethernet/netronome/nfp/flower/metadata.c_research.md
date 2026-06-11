# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/metadata.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/metadata.c`
- Purpose: manages flow metadata resources: stats context IDs, mask IDs, flow lookup tables, and initialization/cleanup of Flower-side hash tables.
- Important symbols/config:
  - Stats ID ring allocator: `nfp_get_stats_entry()` / `nfp_release_stats_entry()`.
  - Mask ID ring allocator and dedupe table: `nfp_mask_alloc()`, `nfp_add_mask_table()`, `nfp_check_mask_add()/remove()`.
  - Flow/stats mappings: `nfp_flower_search_fl_table()`, `nfp_flower_get_fl_payload_from_ctx()`, `stats_ctx_table_params`, `nfp_flower_table_params`.
  - Lifecycle: `nfp_compile_flow_metadata()`, `nfp_modify_flow_metadata()`, `nfp_flower_metadata_init()`, `nfp_flower_metadata_cleanup()`.
- Dependencies: Linux `circ_buf`, `rhashtable`, `jhash`, `jiffies`, conntrack zone/map types from `conntrack.h`, and app-private state from `main.h`.
- Integration role: called before flow insertion/transmit to assign host context and mask ownership; also receives stats updates from firmware via `nfp_flower_rx_flow_stats()`.
- Risks:
  - `nfp_search_mask_table()` matches only on `hash_key`, not mask bytes; a jhash collision would alias distinct masks to one `mask_id`.
  - `nfp_flower_metadata_init()` collapses many different init failures to `-ENOMEM`, reducing diagnosability.
  - Resource alloc/free paths are intertwined with flow-table insertion order; partial failures must preserve ring consistency.
- Study notes: the two key invariants are “stats context maps back to exactly one flow” and “mask IDs are reference-counted across identical masks.”
