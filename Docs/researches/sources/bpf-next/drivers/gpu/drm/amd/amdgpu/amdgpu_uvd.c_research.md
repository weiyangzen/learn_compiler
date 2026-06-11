# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.c

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_uvd.c`
- Purpose: legacy UVD decode block support covering firmware selection/loading, BO allocation, suspend/resume state handling, power management, session-handle lifecycle, IB ring tests, and command-stream parsing/patching.
- Important symbols: `amdgpu_uvd_sw_init/sw_fini` load firmware and allocate per-instance VCPU BOs plus a shared message BO; `amdgpu_uvd_ring_parse_cs` performs a 1- or 2-pass parser over packetized IBs; `amdgpu_uvd_cs_msg_decode` derives minimum DPB/context/image sizes from codec parameters; `amdgpu_uvd_get_create_msg/get_destroy_msg` generate firmware messages for tests and forced cleanup.
- Dependency surface: firmware loader, BO placement/pinning/validation, `drm_sched_entity`, ring/job/IB helpers, RAS state checks, and raw register packet encoding for UVD message submission.
- Integration role: this file is the main software shim that makes old UVD firmware behave like a validated DRM engine: it tracks per-file handles, constrains buffer placement for pre-64-bit-address hardware, and emits test/control messages through the UVD ring.
- Risks: parser logic is security-sensitive because it rewrites guest addresses and validates message contents; several codec-specific size formulas are hardcoded and easy to get wrong; handle tracking uses arrays plus `atomic_cmpxchg`, so mismatched create/destroy messages or per-file collisions are explicit failure paths.
- Study notes: the most important study path is the IB parser: pass 1 enforces placement/segment rules, pass 2 patches addresses and validates message ordering, and `amdgpu_uvd_cs_msg` ties parsed messages back to kernel session-handle accounting.
