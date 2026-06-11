# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.c`
- Purpose: converts user match templates into hardware definer layouts, field-copy metadata, tag masks, and cached firmware definer objects.
- Conversion pipeline: `hws_definer_conv_match_params_to_hl()` parses enabled match criteria blocks (outer, inner, misc, misc2-5), validates unsupported/reserved fields, records tunnel/transport conflict flags, and produces a “header layout” bitmap plus compressed field-copy (`fc`) array. `mlx5hws_definer_calc_layout()` then finds a match/jumbo selector fit.
- Important mechanics: `HWS_SET32/HWS_GET32` manipulate packed tag fields; many per-field setter functions normalize semantic matches into STE encodings, e.g. VLAN qualifier, L3 type, ICMP synthetic words, source GVMI lookup, and flex-parser fields. `hws_definer_best_hl_fit_recu()` is a recursive selector allocator over full DW, limited DW, and byte selectors.
- Caching/object lifecycle: `mlx5hws_definer_get_obj()` caches firmware definer objects by selectors+mask in an LRU-like list with refcounts; `mlx5hws_definer_free()` returns them via `hws_definer_put_obj()`. `mlx5hws_definer_mt_init()` computes layout and instantiates the concrete definer for a match template.
- Dependencies/integration: uses context caps heavily for flex-parser support and selector capabilities, consumes peer context xarray for source GVMI translation, and calls the command layer to create/destroy definer objects.
- Risks: this file encodes a large amount of protocol-specific ABI knowledge and capability gating. Wrong conflict detection or wrong field mapping yields silently incorrect tags. The recursive fit algorithm is greedy/backtracking over a limited selector space; failures return `-E2BIG` and are upstream-significant for complex matcher splitting.
- Study notes: this is one of the highest-value files in the subset. Read it in three passes: match-field conversion, selector fitting, then cache/object lifecycle.
