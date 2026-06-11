# Research: sources/bpf-next/include/uapi/drm/panfrost_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/panfrost_drm.h`
- Purpose: Panfrost DRM ABI for Mali job-manager GPUs, covering BO creation/mapping, parameter queries, render-job submission, optional JM contexts, BO sync/madvise/labels, and debug-oriented perf counters.
- Important symbols/configuration: core ioctls are `SUBMIT`, `WAIT_BO`, `CREATE_BO`, `MMAP_BO`, `GET_PARAM`, `GET_BO_OFFSET`, `MADVISE`, `SET_LABEL_BO`, `JM_CTX_CREATE/DESTROY`, `SYNC_BO`, `QUERY_BO_INFO`; unstable perf counter ioctls are separately called out.
- Important symbols/configuration: submission uses `drm_panfrost_submit` with job descriptor address `jc`, sync objects, BO handle lists, requirements like `PANFROST_JD_REQ_FS`/`CYCLE_COUNT`, and optional `jm_ctx_handle`; BO creation flags are `PANFROST_BO_NOEXEC`, `HEAP`, and `WB_MMAP`.
- Dependencies: includes `drm.h`; uses GEM handles, syncobj handles, DRM ioctl macros, and explicit `__u64` userspace pointers.
- Integration role: userspace allocates BOs, obtains GPU offsets and mmap offsets, builds job descriptors in GPU memory, submits them with dependency syncobjs, and optionally isolates workloads in custom JM contexts with priority control.
- Risks: perfcnt ioctls are intentionally unstable and gated by a module parameter; `PANFROST_BO_WB_MMAP` conflicts with `PANFROST_BO_HEAP`; imported BOs need special handling surfaced via `QUERY_BO_INFO`; many fields require zero padding.
- Study notes: this is a job-manager-era interface, not the newer CSF model. The header also includes coredump decoding structs, which are ABI-visible helpers for userspace tooling rather than submission primitives.
