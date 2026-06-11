# Research: sources/bpf-next/include/drm/display/drm_dp_mst_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp_mst_helper.h`
- Purpose: full public/internal helper surface for DisplayPort MST topology discovery, sideband messaging, payload allocation, and atomic-state integration.
- Important symbols: topology objects `drm_dp_mst_topology_mgr`, `drm_dp_mst_branch`, and `drm_dp_mst_port`; sideband TX/RX/header/body structs for request/reply parsing; atomic state objects `drm_dp_mst_topology_state` and `drm_dp_mst_atomic_payload`; iteration macros for MST private objects in atomic state. The manager embeds locks, work items, AUX pointer, cached DPCD, payload bookkeeping, and delayed-destroy queues.
- Dependencies/integration: depends on DP helper/AUX infrastructure, DRM atomic/private state, connectors, fixed-point arithmetic, workqueues, and Linux reference counting. Driver callbacks create connectors and optionally poll HPD IRQ state during synchronous waits.
- Risks: lifetime/concurrency is the dominant risk. There are separate topology refs and malloc refs, multiple locks (`lock`, `probe_lock`, `qlock`, `up_req_lock`, delayed-destroy lock), plus workqueue-based destruction to avoid lock inversion. Payload start slots are explicitly undefined at atomic-check time, so drivers must follow the documented sequencing rules.
- Study notes: study this header in four passes: topology data model, sideband message model, manager/workqueue/locking model, then atomic payload/state model. The comments are unusually explicit and are part of the API contract.
