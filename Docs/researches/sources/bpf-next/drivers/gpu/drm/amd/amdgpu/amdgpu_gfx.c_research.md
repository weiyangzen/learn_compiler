# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c`
- Purpose: central GFX/compute control path for AMDGPU. It manages queue bitmap policy, KIQ/KCQ/KGQ setup, MQD allocation, GFXOFF power gating, RAS hooks, sysfs/debugfs controls, cleaner-shader isolation, and power-profile/idleness handling.
- Important symbols/configuration: queue bit helpers (`amdgpu_gfx_mec_queue_to_bit`, `amdgpu_queue_mask_bit_to_mec_queue`), policy gates (`amdgpu_async_gfx_ring`, `amdgpu_compute_multipipe`, `amdgpu_num_kcq`), KIQ lifecycle (`amdgpu_gfx_kiq_*`), MQD SW state (`amdgpu_gfx_mqd_sw_init/fini`), GFXOFF request counting (`gfx_off_req_count`), isolation sysfs (`enforce_isolation`, `run_cleaner_shader`), XCP partition sysfs, reset-mask sysfs, and debugfs sched masks.
- Dependencies: heavily coupled to `amdgpu_ring`, BO/kernel allocations, MES legacy queue map/unmap, XCP/XCC topology, DPM/SMU power APIs, RAS/IRQ plumbing, KFD scheduler hooks, runtime PM, and firmware headers for CP microcode parsing.
- Integration role: this is the orchestration layer between low-level per-ASIC callbacks (`kiq_pm4_funcs`, `adev->gfx.funcs`) and user/driver-visible control planes (sysfs/debugfs, runtime queue enablement, RAS, isolation). Other blocks populate structures declared in `amdgpu_gfx.h`; this file applies shared policy.
- Risks: several state machines are delicate and reference-count based (`gfx_off_req_count`, `userq_sch_req_count`), so imbalance bugs are only caught by `WARN_ON_ONCE`; KIQ register access and TLB-like waits spin/poll around reset/IRQ edge cases; MQD init has partial-allocation failure paths that can leave earlier allocations for later cleanup; `queue_mask` is `u64`, and code explicitly warns future hardware with >64 set-resource bits would need redesign.
- Study notes: trace the lifecycle in this order: queue acquisition -> KIQ init -> MQD init -> queue map/unmap -> sysfs/debugfs controls. The isolation path is especially important: ring begin/end hooks gate KFD scheduling, and `amdgpu_gfx_enforce_isolation_handler` decides when user queues resume.
