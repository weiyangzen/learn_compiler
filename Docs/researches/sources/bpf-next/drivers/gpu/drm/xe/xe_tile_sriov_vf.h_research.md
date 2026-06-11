# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf.h`
- Purpose: Public VF tile self-configuration accessor interface.
- Important symbols/config: Declares GGTT size/base and LMEM size getters/setters.
- Dependencies/integration/risk/study: Small companion to the `.c` file and `xe_tile_sriov_vf_types.h`. Used by VF recovery/provisioning readers rather than PF provisioning writers.
