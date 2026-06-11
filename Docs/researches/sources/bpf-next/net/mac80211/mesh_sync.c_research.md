# Research: sources/bpf-next/net/mac80211/mesh_sync.c

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh_sync.c`
Purpose: mesh timing synchronization support, currently implementing neighbor-offset synchronization. It measures TSF offset from received beacons, tracks clock drift, and schedules TSF correction work.

- Important symbols:
  - Constants `TOFFSET_MINIMUM_ADJUSTMENT`, `TOFFSET_SET_MARGIN`, `TOFFSET_MAXIMUM_ADJUSTMENT` define local policy thresholds, explicitly noted as non-standard.
  - `struct sync_method` pairs a sync method ID with `ieee80211_mesh_sync_ops`.
  - `mesh_sync_adjust_tsf()` applies the accumulated negative correction either via driver offset support or explicit TSF get/set.
  - `mesh_sync_offset_rx_bcn_presp()` derives `t_offset`, updates per-peer setpoints, rejects peers adjusting TBTT, and accumulates maximum clock drift.
  - `mesh_sync_offset_adjust_tsf()` turns accumulated drift into deferred mesh work via `MESH_WORK_DRIFT_ADJUST`.
  - `ieee80211_mesh_sync_ops_get()` exposes the method table.
- Dependencies/configuration:
  - Depends on driver TSF hooks (`drv_offset_tsf`, `drv_get_tsf`, `drv_set_tsf`) and RX timestamp support.
  - Uses `ifmsh->mesh_sp_id` to verify the active synchronization mode.
- Integration role:
  - Provides pluggable sync ops consumed elsewhere in mesh beacon/probe processing and mesh workqueue handling.
  - Bridges RX measurements to deferred TSF adjustment work instead of adjusting directly in receive context.
- Risks:
  - Only neighbor-offset sync is present; unsupported methods return `NULL`.
  - TSF correction uses local heuristics and driver capability fallbacks; low-quality timestamps or absent TSF support reduce precision.
  - Large offset jumps reset the setpoint, treating them as peer restarts or instability.
- Study notes:
  - This file is small but tightly coupled to beacon RX and workqueue scheduling elsewhere.
  - The distinction between `t_offset`, `t_offset_setpoint`, and accumulated `sync_offset_clockdrift_max` is the main concept to internalize.
