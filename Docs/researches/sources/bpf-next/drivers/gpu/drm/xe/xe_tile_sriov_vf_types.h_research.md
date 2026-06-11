# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf_types.h`
- Purpose: Defines the VF tile self-configuration payload.
- Important symbols/config: `struct xe_tile_sriov_vf_selfconfig` with `ggtt_base`, `ggtt_size`, and `lmem_size`.
- Dependencies/integration/risk/study: Embedded in `struct xe_tile` under the VF SR-IOV union branch. Minimal data definition but central to VF-side post-migration configuration.
