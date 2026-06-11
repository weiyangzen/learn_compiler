# Research: sources/bpf-next/drivers/rapidio/rio-scan.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/rio-scan.c`
- Purpose: core RapidIO fabric enumeration/discovery engine. It allocates destination IDs/component tags, walks peer topology recursively, creates `rio_dev`/`rio_net` objects, initializes switch routing, and marks enumeration complete.
- Important symbols: `struct rio_id_table` and `rio_destid_*()` manage per-network destID allocation with a bitmap; `next_destid`/`next_comptag` are file-static global counters reused during a scan; `rio_setup_device()` is the central constructor for `rio_dev`; `rio_enum_peer()` and `rio_disc_peer()` are the recursive topology walkers; `rio_enum_mport()`/`rio_disc_mport()` are the public scan entrypoints.
- Dependencies: relies heavily on low-level maintenance/config access helpers from the RIO core (`rio_mport_read_config_32`, `rio_route_add_entry`, `rio_enable_rx_tx_port`, `rio_mport_get_feature`, `rio_add_device`, `rio_pw_enable`) plus kernel device-model/list/locking APIs.
- Integration role: registered as `rio_scan_ops` through `rio_register_scan()` in `rio_basic_attach()`, optionally auto-started by module parameter `scan`. Switch drivers plug in later through `rdev->rswitch->ops`, and EM init is delegated via `rio_init_em()`.
- Risks: `next_destid` and `next_comptag` are global, not per-network, so concurrent scans or unexpected reentry would be fragile; enumeration error paths partly clear locks but do not obviously unwind partially built device graphs; discovery assumes route tables and component tags are already coherent; recursion depth matches topology depth.
- Study notes: compare enumeration vs discovery paths carefully. Enumeration assigns IDs and clears route tables; discovery trusts existing destIDs/routes and later reconstructs cached `route_table[]` state.
