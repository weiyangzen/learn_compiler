# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.h`
- Purpose: declarations for MSM syncobj helper routines and the small post-dependency descriptor type.
- Important symbols: `struct msm_syncobj_post_dep` carries target syncobj, optional timeline point, and optional `dma_fence_chain`.
- Integration role: included by submit and VM_BIND code to share syncobj parsing/update helpers.
- Study notes: thin header; most behavior lives in `msm_syncobj.c`.
