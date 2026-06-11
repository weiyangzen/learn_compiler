# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_vf.c`
- Purpose: VF-side tile-local storage/accessors for self-provisioned GGTT and LMEM assignments, used especially during post-migration fixups.
- Important symbols/config: `xe_tile_sriov_vf_{ggtt,ggtt_base,lmem}()` getters and corresponding `_store()` setters; `ggtt_base` uses `READ_ONCE/WRITE_ONCE`.
- Dependencies/integration/risk/study: State lives in `tile->sriov.vf.self_config`. The doc explains the migration motivation: GGTT nodes may need rebasing if the VF-owned GGTT slice shifts on the target host.
