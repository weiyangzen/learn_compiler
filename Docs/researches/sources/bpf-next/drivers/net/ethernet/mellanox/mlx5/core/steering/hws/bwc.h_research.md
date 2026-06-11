# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.h`
- Purpose: types and API for BWC matchers/rules.
- Important configuration: initial matcher size log, resize step, load threshold percent, polling timeout, AT attach batch size, and maximum action count.
- Key structs: `mlx5hws_bwc_matcher_size` splits RX/TX capacity tracking; `mlx5hws_bwc_matcher` owns underlying HWS matcher/template state plus optional complex data and per-queue rule lists; `mlx5hws_bwc_rule` wraps an HWS rule and links complex subrules.
- Integration helpers: `mlx5hws_bwc_queues()` reserves half of non-control queues for BWC and `mlx5hws_bwc_get_queue_id()` maps a BWC-local queue index into the context’s send-queue array.
- Dependencies: requires context, matcher, rule, action types, atomics, and complex subrule data declarations.
- Risks: queue partitioning logic is encoded inline here; any change to queue layout affects all BWC call sites.
- Study notes: read with `bwc.c`; this header names the public/simple vs complex split and the RX/TX-specific resize accounting.
