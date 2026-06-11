# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_arfs.c

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_arfs.c`
- Purpose: implements accelerated Receive Flow Steering state management on the PF VSI by programming/removing Flow Director perfect filters based on observed flows.
- Important symbols/configuration: `ice_rx_flow_steer()` is the ingress point from netdev RFS; it validates skb/flow type, hashes into one of `ICE_MAX_ARFS_LIST` buckets, updates or allocates `struct ice_arfs_entry`, and schedules the service task; `ice_sync_arfs_fltrs()` walks all buckets and materializes deferred add/delete work into hardware via `ice_fdir_write_fltr`; UDP expiry is time-based via `ICE_ARFS_TIME_DELTA_EXPIRATION`, while generic expiry also uses `rps_may_expire_flow`.
- Dependencies: depends on `struct ice_vsi` aRFS fields from `ice.h`, Flow Director filter programming, RFS flow dissector/RPS helpers, atomic counters, jiffies/time helpers, and service-task scheduling.
- Integration role: bridges software flow-steering decisions from the network stack into hardware receive queue steering, while tracking active perfect-filter usage so other Flow Director logic can query contention by flow type.
- Risks: memory allocation uses `devm_kzalloc(..., GFP_ATOMIC)` in fast paths and `devm_kfree` for per-flow objects, which works but couples a transient data structure to device-managed allocation; the expiry helper’s `time_in_range64(time_activated + delta, time_activated, now)` is subtle and worth re-checking when reasoning about UDP timeout semantics; active filter counters are decremented when an active flow is retargeted before the replacement has been re-added.
- Study notes: state machine is `ICE_ARFS_INACTIVE -> ICE_ARFS_ACTIVE -> ICE_ARFS_TODEL`; hardware programming is intentionally decoupled from the steering call and deferred to the service task.
