# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.c`
- Purpose: helpers to translate MSM syncobj UAPI arrays into DRM scheduler dependencies and post-submit syncobj updates.
- Input deps: `msm_syncobj_parse_deps()` copies each `drm_msm_syncobj` from userspace, validates timeline support and flags, adds the dependency to the scheduler job, and optionally returns syncobjs that must be reset after submission.
- Output deps: `msm_syncobj_parse_post_deps()` copies output syncobj descriptors, validates flags, allocates timeline chain nodes when needed, and resolves syncobj handles.
- Completion handling: `msm_syncobj_reset()` clears requested input syncobjs; `msm_syncobj_process_post_deps()` either adds a timeline point or replaces the syncobj fence with the submit fence.
- Integration role: shared by both GEM submit and VM_BIND ioctl paths.
- Risks/study notes: user copy uses `min(syncobj_stride, sizeof(syncobj_desc))`, so short strides are accepted but leave trailing fields zeroed; callers must free returned arrays and any allocated chains.
