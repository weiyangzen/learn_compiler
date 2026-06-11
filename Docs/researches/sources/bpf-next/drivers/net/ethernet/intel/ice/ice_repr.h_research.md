# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.h

Source group: `group-002504-c0ac7e45c245`
Grouped report: `Docs/researches/groups/group-002504-c0ac7e45c245_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.h`
Purpose: small interface header for representor objects and helper APIs.

Important symbols/configuration:
- `struct ice_repr_pcpu_stats`: per-CPU packet/byte/drop counters protected by `u64_stats_sync`.
- `enum ice_repr_type`: distinguishes VF vs SF representors.
- `struct ice_repr`: binds source VSI, netdev, metadata destination, bridge port, per-CPU stats, parent MAC, backing VF/SF union, and behavior ops (`add`, `rem`, `ready`).
- Public API: create/destroy/start/stop queue helpers, netdev-to-repr conversion, stats increment helpers, lookup by ID.

Dependencies:
- Linux `dst_metadata.h`.
- ICE core types such as `ice_vsi`, `ice_vf`, `ice_dynamic_port`, `ice_pf`, `ice_esw_br_port`.

Integration role:
- Shared object model between representor management code and other ICE subsystems that need to identify or operate on representors.

Risks:
- The `ops.ready` name is semantically unclear given its use in `ice_repr.c`.
- The VF/SF union assumes callers branch correctly on `type`; misuse would be unsafe.

Study notes:
- This header is intentionally thin; most behavior lives in `ice_repr.c`.
- `id` maps to `src_vsi->vsi_num`, which is the representor lookup key used by `ice_repr_get`.
