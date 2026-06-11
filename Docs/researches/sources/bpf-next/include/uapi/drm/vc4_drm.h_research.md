# Research: sources/bpf-next/include/uapi/drm/vc4_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/vc4_drm.h`
- Purpose: Broadcom VC4 DRM UAPI for command-list submission, BO/shader BO management, waiting, hang-state capture, tiling/label/madvise helpers, and perf monitoring.
- Important symbols/configuration: ioctl set is compact and centered on `DRM_VC4_SUBMIT_CL`; render-target surface metadata is encoded by `drm_vc4_submit_rcl_surface`; submission flags include `VC4_SUBMIT_CL_USE_CLEAR_COLOR` and fixed tile-order controls.
- Core ABI surface: unlike V3D, command/state data is copied from plain userspace memory (`bin_cl`, `shader_rec`, `uniforms`) instead of preexisting BO-resident command streams; BO references are indirect through `bo_handles`; separate ioctls create ordinary BOs and immutable shader BOs.
- Dependencies/integration: depends on `drm.h`; integrates with syncobj wait/signal handles in submit, returns seqnos for older wait paths, and exposes performance counters plus debug hooks (`GET_HANG_STATE`, `LABEL_BO`, `GEM_MADVISE`).
- Risks/study notes: the file explicitly documents validation-driven design because VC4 lacks an MMU, so command/uniform/shader layout is security-sensitive. Study the submit struct carefully: it embeds render pass setup, BO reference indirection, and sync/perf hooks in one ABI object.
