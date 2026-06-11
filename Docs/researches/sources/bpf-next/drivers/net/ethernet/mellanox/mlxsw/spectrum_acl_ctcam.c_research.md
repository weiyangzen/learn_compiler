# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_ctcam.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_ctcam.c`
- Purpose: classic TCAM backend utilities for region resize/move, priority placement, and entry programming using `PTCE2`.
- Important symbols: `mlxsw_sp_acl_ctcam_region_resize()` and `_move()` drive `PTAR`/`PRCR`; `mlxsw_sp_acl_ctcam_region_entry_insert()` encodes key/mask, asks region-specific ops to reserve placement, copies the first action set inline, and writes the entry; `parman` manages sorted indices and triggers resize/move callbacks.
- Dependencies/integration: used directly by C-TCAM backends and as spillover target from A-TCAM; relies on AFK encoding, AFA first-action-set extraction, and `parman` for ordered placement.
- Risks: hardware move/remove helpers do not surface write failures; add/remove ordering must stay consistent with `parman` indices or hardware offsets drift; `fillup_priority` changes whether logical priority is converted into hardware priority or zeroed.
- Study notes: this file is intentionally thin. Most policy lives above it; this layer mostly turns “sorted entry at index N” into hardware register writes.
