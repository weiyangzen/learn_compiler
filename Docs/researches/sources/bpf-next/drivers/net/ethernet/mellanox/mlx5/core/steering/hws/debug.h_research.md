# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.h`
- Purpose: small interface for the debug dump subsystem.
- Important symbols: `HWS_DEBUG_FORMAT_VERSION`, `HWS_PTR_TO_ID()` pointer compaction helper, `mlx5hws_debug_icm_to_idx()` ICM-address normalization, and resource-type enum values starting at 4000.
- Integration role: shared schema constants for `debug.c` and likely external dump parsers.
- Risks: pointer-to-id truncates to low 32 bits; it is suitable for correlation within a dump, not as a unique stable identifier.
- Study notes: the enum names tell you the intended dump granularity even before reading `debug.c`.
