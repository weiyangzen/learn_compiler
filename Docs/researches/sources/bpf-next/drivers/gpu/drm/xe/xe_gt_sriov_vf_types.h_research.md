# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_types.h`
- Purpose: defines VF-side GT virtualization state layout.
- Important symbols: `xe_gt_sriov_vf_selfconfig`, `xe_gt_sriov_vf_runtime`, `xe_gt_sriov_vf_migration`, and top-level `xe_gt_sriov_vf`.
- Dependencies/integration: runtime register cache is a dynamic array of `{offset,value}` pairs used by `bsearch`; migration struct stores worker state, waitqueue, scratch buffer, debug knobs, and visibility flags.
- Risks: several booleans in migration state are concurrency-sensitive and paired with `READ_ONCE/WRITE_ONCE`; `resfix_marker` is only `u8`, so wraparound is expected and zero is avoided explicitly.
- Study notes: this file is the data-model companion to the long migration recovery logic in `xe_gt_sriov_vf.c`.
