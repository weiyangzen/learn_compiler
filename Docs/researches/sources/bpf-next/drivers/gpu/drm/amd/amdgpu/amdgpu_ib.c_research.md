# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ib.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ib.c`
- Purpose: indirect-buffer allocation, submission, pool management, IB self-tests, and SA debugfs reporting.
- Important symbols/configuration: `amdgpu_ib_get/free`, `amdgpu_ib_schedule`, IB pools (`AMDGPU_IB_POOL_*`), ring test timeouts, and debugfs `amdgpu_sa_info`.
- Dependencies: SA BO suballocator, ring callback table (`emit_ib`, `emit_mem_sync`, `emit_frame_cntl`, etc.), VM flush logic, job/fence objects, HDP flush/invalidate helpers, and ring test hooks.
- Integration role: this is the generic submission composer that turns prepared IBs plus job metadata into ring packets, fences, VM flushes, context-switch state, and optional secure/shadow sequences.
- Risks: `amdgpu_ib_schedule` is dense and callback-driven, so behavior changes by ring type and ASIC; job-less test submissions allocate their own fence object and have a separate cleanup path; primary GFX ring IB test failure disables acceleration, while other ring failures only mark those schedulers not ready.
- Study notes: read `amdgpu_ib_schedule` in phases: allocate ring space -> decide pipeline/VM flush -> emit frame/IBs -> emit fence -> commit. The `status` bits and `need_ctx_switch` gating explain most of the packet sequencing.
