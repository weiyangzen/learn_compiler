# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/cls.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/cls.c`
Purpose: ABM traffic-control classifier offload for `u32` filters, translating DSCP-based `tc u32` matches into firmware queue-band priority maps.

Important symbols/configuration:
- `struct nfp_abm_u32_match` stores offloaded rule handle, target band, and condensed 8-bit DSCP mask/value.
- `nfp_abm_u32_check_knode()` aggressively validates that only a very small `u32` subset is allowed:
  - no actions
  - no linked nodes
  - exactly one key
  - no variable offsets/hashing/mark matches
  - only IPv4/IPv6 DSCP field matching
  - classid must fit available bands.
- `nfp_abm_update_band_map()` packs band selections into `alink->prio_map` according to firmware bit width and `abm->num_prios/num_bands`.
- `nfp_abm_u32_knode_replace()` rejects conflicting mappings and updates or inserts an offloaded match.
- `nfp_abm_setup_tc_block_cb()` hooks into `TC_SETUP_BLOCK` handling and only accepts `TC_SETUP_CLSU32`.

Dependencies:
- TC classifier/UAPI structures (`tc_cls_u32_knode`, `flow_block_offload`), `nfp_abm_link`, firmware programming via `nfp_abm_ctrl_prio_map_update()`.
- Uses `extack` messaging heavily for user-visible rejection reasons.

Integration role:
- Policy translation layer between Linux TC u32 classifier semantics and the ABM firmware’s DSCP-to-band map model.
- Updates qdisc offload state indirectly through `nfp_abm_update_band_map()`.

Risks:
- Supported classifier subset is intentionally narrow; unsupported constructs fail with `-EOPNOTSUPP`.
- Conflict detection is mask/value based and assumes overlapping DSCP spaces with different bands are invalid.
- `err_delete` path deletes existing offload state on replace failure, so failed updates can remove prior mappings for the same handle.

Study notes:
- This is not generic TC offload; it is specifically DSCP-class-selector to queue-band mapping.
- Read alongside `ctrl.c` to see how the packed `prio_map` reaches firmware.
