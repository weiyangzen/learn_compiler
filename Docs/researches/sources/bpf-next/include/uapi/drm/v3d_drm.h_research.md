# Research: sources/bpf-next/include/uapi/drm/v3d_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/v3d_drm.h`
- Purpose: Broadcom V3D userspace ABI for BO management, render/TFU/CSD/CPU job submission, syncobj-based synchronization, parameter discovery, and performance monitoring.
- Important symbols/configuration: ioctl set spans `SUBMIT_CL`, `SUBMIT_TFU`, `SUBMIT_CSD`, `SUBMIT_CPU`, perfmon management, and BO helpers; extension framework is built on `struct drm_v3d_extension` with IDs for multi-sync, indirect CSD, timestamp queries, and performance-query helpers.
- Core ABI surface: `drm_v3d_submit_cl` is the render path with BCL/RCL ranges, BO handle lists, optional perfmon, and extensions; `drm_v3d_submit_tfu` and `drm_v3d_submit_csd` cover blit/compute paths; `drm_v3d_submit_cpu` turns the CPU queue into an explicit query-management engine.
- Dependencies/integration: depends on `drm.h`; integrates GEM BO handles, DRM syncobjs/timeline points (`drm_v3d_sem`), per-queue synchronization (`enum v3d_queue`), and perfmon/query facilities exposed through both dedicated ioctls and submit extensions.
- Risks/study notes: extension-linked lists and mixed submission queues make this ABI flexible but easy to misuse. Reserved/MBZ fields are common. Study the base submit structs first, then the extension mechanism, then perfmon/query extensions, because that is where most recent ABI growth is concentrated.
