# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/health.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/health.h`
- Purpose: declares the driver’s devlink-health data structures and entry points.
- Important symbols/configuration: `enum ice_mdd_src`; `struct ice_health` embeds four reporter pointers, a tagged `tx_hang_buf` staging area for non-sleeping contexts, and cached FW/port health-status elements.
- Dependencies: relies on devlink health reporter types and AQ health event structs, but keeps includes light with forward declarations.
- Integration role: this header is included by core driver code via `ice.h`, making health reporting a first-class PF facility.
- Risks: comment/docs imply the `tx_hang_buf` is used from non-sleeping context, so callers must avoid races when preparing vs reporting.
- Study notes: the tagged struct-group naming (`ice_health_tx_hang_buf`) is relevant because `health.c` accesses it by that generated member type.
