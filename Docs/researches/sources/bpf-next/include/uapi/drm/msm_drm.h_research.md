# Research: sources/bpf-next/include/uapi/drm/msm_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/msm_drm.h`
- Purpose: Qualcomm MSM/Adreno DRM ABI spanning param query/set, GEM lifecycle, CPU prep/fini, command submission, fences/syncobjs, submitqueues, madvise, and newer VM_BIND-based virtual memory management.
- Important symbols/configuration: `drm_msm_param` exposes `MSM_PARAM_*` capabilities, including the opt-in `MSM_PARAM_EN_VM_BIND`; BO policy is `MSM_BO_*`; GEM metadata is multiplexed through `drm_msm_gem_info` with `MSM_INFO_*`; CPU synchronization uses `drm_msm_gem_cpu_prep/fini`.
- Important symbols/configuration: submission is centered on `drm_msm_gem_submit`, with per-buffer `drm_msm_gem_submit_bo`, reloc-based `drm_msm_gem_submit_cmd`/`reloc`, fence-fd and syncobj flags, plus queue selection; newer address-space management is `drm_msm_vm_bind` with `drm_msm_vm_bind_op`.
- Dependencies: includes `drm.h`; depends on fixed-width types, `DRM_IO*` macros, and syncobj concepts. The file explicitly documents ABI constraints: use `__u64` instead of pointers, keep natural alignment, and only extend ioctls compatibly at the tail.
- Integration role: older userspace can use per-submit BO tables and reloc patching; newer userspace can enable VM_BIND once, allocate IOVA explicitly, maintain resident sets outside submit ioctls, and synchronize VM updates with fences/syncobjs and dedicated submitqueues.
- Risks: `MSM_PARAM_EN_VM_BIND` is a one-way mode switch with broad semantic changes; some params are deprecated or write-only debugging hooks (`COMM`, `CMDLINE`, `SYSPROF`); submit flags are dense and cross-coupled; reloc entries must be sorted; many modes change fault recovery behavior.
- Study notes: this header captures a transition from classic reloc-driven GEM submit to explicit VM management. Read it as two models sharing one file: legacy submit/reloc flow and modern VM_BIND/submitqueue flow.
