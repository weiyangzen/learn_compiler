# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_definer.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_definer.c`
- Purpose: caches and refcounts match-definer firmware objects by their exact selector/mask configuration.
- Important symbols: `dr_definer_compare()`, `dr_definer_find_obj()`, `dr_definer_create_obj()`, `mlx5dr_definer_get()/put()`.
- Dependencies: xarray storage in `dmn->definers_xa`, command create/destroy definer, refcounts.
- Integration role: shared resource manager for features like range match that need firmware definers.
- Risks: lookup is linear over the xarray contents, not keyed by the full selector tuple; code rejects definer ids above `0xff` because STE format only stores 8 bits.
- Study notes: the cache key includes `format_id`, DW selectors, byte selectors, and raw `match_mask`; any mismatch creates a new firmware object.
