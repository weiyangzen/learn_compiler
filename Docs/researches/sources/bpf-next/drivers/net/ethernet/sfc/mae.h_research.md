# Research: sources/bpf-next/drivers/net/ethernet/sfc/mae.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mae.h`
Public MAE interface header exposing the EF100 offload control-plane surface: `struct mae_mport_desc`, `struct efx_mae`, `struct mae_caps`, and all allocation/rule/table APIs consumed by higher-level TC/offload code. It integrates `mae.c` with the rest of the driver and carries the main in-memory shapes for mport descriptions and capability bitmaps. Risks visible in the header are API hygiene issues: `efx_mae_lookup_mport` is declared twice with different parameter naming/meaning, and `efx_mae_put_mport` is declared without an implementation in this subset. Study note: `MAE_NUM_FIELDS` is derived from firmware field numbering, so capability arrays are indexed by MAE field IDs directly.
