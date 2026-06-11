# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sched.h

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sched.h`
- Purpose: public scheduler header defining layer constants, RL profile math/burst constants, aggregator/profile bookkeeping structs, and exported scheduler APIs.
- Important symbols/configuration:
  - Layer/layout constants: `ICE_SCHED_5_LAYERS`, `ICE_SCHED_9_LAYERS`, `ICE_QGRP_LAYER_OFFSET`, `ICE_VSI_LAYER_OFFSET`, `ICE_AGG_LAYER_OFFSET`.
  - Burst-size encoding constants: `ICE_64_BYTE_GRANULARITY`, `ICE_KBYTE_GRANULARITY`, min/max allowed burst sizes.
  - RL profile math constants: `ICE_RL_PROF_*`, `ICE_PSM_CLK_*`.
  - Persistent software state: `struct ice_aqc_rl_profile_info`, `struct ice_sched_agg_vsi_info`, `struct ice_sched_agg_info`.
- Dependencies:
  - Pulls in `ice_common.h` for core driver types and bandwidth/scheduler enums.
  - Exposes APIs consumed by other ICE modules for scheduler init, VSI config, aggregation, queue/VSI BW limits, and replay.
- Integration role:
  - Defines the scheduler subsystem contract other files use instead of reaching into `ice_sched.c` internals.
  - Encodes assumptions about layer numbering and replay bookkeeping shared across reset/rebuild code.
- Risks:
  - Locking requirements are mostly documented in `.c` only; the header exposes mutable APIs without conveying which need `sched_lock`.
  - API surface is large, so misuse by callers is possible if they do not understand layer semantics or replay state.
- Study notes:
  - Treat this as the index for the scheduler subsystem: first identify exported entry points here, then map them to implementations in `ice_sched.c`.
