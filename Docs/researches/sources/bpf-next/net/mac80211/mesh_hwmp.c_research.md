# Research: sources/bpf-next/net/mac80211/mesh_hwmp.c

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh_hwmp.c`
Purpose: Hybrid Wireless Mesh Protocol implementation. It builds/parses PREQ/PREP/PERR/RANN management IEs, maintains route freshness/metrics, drives discovery retries, and chooses forwarding behavior for path selection frames.

- Important symbols:
  - IE accessor macros (`PREQ_IE_*`, `PREP_IE_*`, `PERR_IE_*`) decode packed management elements, with `AE_F_SET()` handling address-extension layouts.
  - `mesh_path_sel_frame_tx()` is the common encoder/transmitter for PREQ/PREP/RANN.
  - `mesh_path_error_tx()` builds deferred PERR frames and rate-limits them with `ifmsh->next_perr`.
  - `ieee80211s_update_metric()` and `airtime_link_metric_get()` maintain EWMA loss/rate estimates and derive the airtime metric; `LINK_FAIL_THRESH` can trigger `mesh_plink_broken()`.
  - `hwmp_route_info_get()` is the main route-learning path: it validates sequence numbers, updates originator/transmitter `mesh_path`s, changes next hop, flushes fast-tx cache on path changes, and releases queued frames.
  - `mesh_queue_preq()`, `mesh_path_start_discovery()`, `mesh_path_timer()` implement queued/discrete discovery with retry/backoff and fallback-to-gate behavior.
- Dependencies/configuration:
  - Depends heavily on `mesh.h` contracts plus peer state from `sta_info`.
  - Uses mesh config fields in `sdata->u.mesh.mshcfg` for traversal times, retry counts, TTLs, confirmation intervals, refresh thresholds.
  - Assumes parsed management elements come from `ieee802_11_parse_elems()`.
- Integration role:
  - RX entrypoint is `mesh_rx_path_sel_frame()`, which validates peer link establishment before processing HWMP action frames.
  - TX path integration happens via `mesh_nexthop_lookup()` / `mesh_nexthop_resolve()`: if no active path exists, traffic is queued on `mpath->frame_queue` and discovery starts.
  - Interacts with the path table for creation/update/deletion and with fast-xmit cache invalidation on route changes.
- Risks:
  - Frame parser currently accepts only fixed PREQ/PREP/PERR lengths (`37`, `31`, `15`), explicitly excluding multi-destination or AE variants.
  - Sequence-number freshness logic is subtle: reboot/bounce handling uses `MAX_SANE_SN_DELTA`, and stale logic errors would blackhole or flap routes.
  - Discovery is timer and queue driven; races around `MESH_PATH_REQ_QUEUED`/`RESOLVING` are correctness-critical.
  - Macros `disc_timeout_jiff(s)` and `root_path_confirmation_jiffies(s)` reference `sdata` internally rather than the macro argument; usage is consistent here but brittle.
- Study notes:
  - Read `hwmp_route_info_get()` first; it explains how routing state is learned.
  - Then follow the unresolved-data flow: `mesh_nexthop_resolve()` -> `mesh_queue_preq()` -> `mesh_path_start_discovery()` -> `mesh_path_timer()`.
