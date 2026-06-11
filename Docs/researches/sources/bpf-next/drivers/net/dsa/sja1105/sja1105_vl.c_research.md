# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_vl.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_vl.c`
- Purpose: implements SJA1105 “Virtual Link” offload, including TC redirect-based PSFP lookup entries, time-triggered VL gating, composition of a global gating subschedule, and hardware stats reads for time-triggered VL errors.
- Important symbols: `sja1105_insert_gate_entry()` maintains a globally time-sorted gate list with conflict detection; `sja1105_compose_gating_subschedule()` flattens per-rule gate schedules into one cycle; `sja1105_init_virtual_links()` rebuilds `BLK_IDX_VL_*` tables; `sja1105_vl_redirect`, `sja1105_vl_gate`, `sja1105_vl_delete`, `sja1105_vl_stats` are the user-facing operations.
- Dependencies/integration: depends on tc-gate action structs, DSA 802.1Q helpers for VLAN-unaware matching defaults, `sja1105_tas` for conflict checks and final schedule generation, and the static-config table packing layer.
- Risks: table rebuilds are full reallocation; VL lookup sorting is O(n^2). Only time-triggered critical VL population is visible here; the long comment describes rate-constrained VL behavior, but this prompt does not show equivalent table programming. `prio` in `sja1105_vl_gate()` is unused in visible code.
- Study notes: the large comment is effectively the design spec. Also note the two lookup modes: PSFP-like (`format == 0`) vs ARINC664-like (`format == 1`), though this file visibly builds PSFP entries.
