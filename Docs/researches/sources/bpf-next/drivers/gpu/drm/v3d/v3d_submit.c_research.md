# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_submit.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_submit.c`
- Purpose: ioctl-side submission and job construction for CL, TFU, CSD, and CPU work, including BO lookup, reservation locking, syncobj dependency parsing, job dependency chains, and out-fence publication.
- Important symbols: `v3d_lock_bo_reservations`, `v3d_lookup_bos`, `v3d_job_init`, `v3d_push_job`, `v3d_attach_fences_and_unlock_reservation`; ioctl entrypoints `v3d_submit_cl_ioctl`, `v3d_submit_tfu_ioctl`, `v3d_submit_csd_ioctl`, `v3d_submit_cpu_ioctl`; extension parsing via `v3d_get_extensions`.
- Dependencies/configuration: relies on DRM GEM lookup/locking, DRM scheduler dependency APIs, syncobj APIs, per-file scheduler entities, job types/queues defined in V3D headers, and user ABI structs like `drm_v3d_submit_*` and `drm_v3d_extension`.
- Integration role: bridges userspace ABI to the scheduler backend in `v3d_sched.c`; it allocates concrete job objects, wires dependencies like `bin -> render -> cache_clean` or `cpu -> csd -> clean`, and attaches finished fences back to BO reservations and syncobjs.
- Risks: extension parsing is stateful and mixes multiple optional features; error unwinding is intricate, especially for multisync and indirect-CSD subjobs; some cleanup paths free raw query arrays after `v3d_job_cleanup`, so the ownership contract is worth checking carefully when extending job types.
- Study notes: multisync support keys off `DRM_V3D_EXT_ID_MULTI_SYNC`; CPU jobs are extension-driven and validated against `cpu_job_bo_handle_count[]`; indirect CSD CPU submission pre-creates actual GPU CSD and cache-clean jobs, then publishes the final sync on the clean job rather than the CPU prepass.
