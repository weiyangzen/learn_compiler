# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_matchall.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_matchall.c`
- Purpose: TC matchall offload for two actions only: hardware mirroring and VCAP lookup enable/disable via `goto`.
- Important symbols: `sparx5_tc_matchall_replace()` enforces a single action, allocates `sparx5_mall_entry`, and dispatches to `sparx5_mirror_add()` or `vcap_enable_lookups()`; `sparx5_tc_matchall_destroy()` and `sparx5_tc_matchall_stats()` use the stored `mall_entries` list.
- Dependencies: `sparx5_mirror.c` for mirror programming, VCAP lookup-enable API, and `struct sparx5_mall_entry` storage in main driver state.
- Integration role: provides coarse, per-port matchall offload distinct from flower’s structured rule programming.
- Risks: only one action per filter is allowed; mirror stats are port-derived, not per-flow counters; on mirror-add errors the function returns without freeing the just-allocated `mall_entry`, which looks like a leak in the visible code.
- Study notes: `FLOW_ACTION_GOTO` here is not rule chaining inside flower; it appears to enable classifier lookups for a chain on the port and is tracked by cookie for later disable.
