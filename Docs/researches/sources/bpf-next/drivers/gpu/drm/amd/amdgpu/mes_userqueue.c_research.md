# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_userqueue.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_userqueue.c`
- Purpose: MES-backed user queue management: create MQDs/context BOs, map/unmap hardware queues, pin/translate write-pointer BOs, detect hung queues, and preempt/restore gangs.
- Important symbols: `userq_mes_funcs`, `mes_userq_mqd_create()`, `mes_userq_map()`, `mes_userq_unmap()`, `mes_userq_detect_and_reset()`, `mes_userq_preempt()`, `mes_userq_restore()`, `mes_userq_create_wptr_mapping()`.
- Dependencies: deep integration with `amdgpu_mes`, VM/BO APIs, `drm_exec`, user-copy helpers (`memdup_user`), queue-specific MQD init callbacks from `adev->mqds[]`, wedge reporting, and user queue fence forcing.
- Integration role: this is the bridge between userspace-provided queue metadata and MES scheduler commands. It packages queue state into `mes_add_queue_input`/`mes_remove_queue_input`, validates user VAs for EOP/CSA/shadow buffers, and keeps per-queue firmware context BOs.
- Risks: several `memdup_user()` error paths convert all failures to `-ENOMEM` instead of returning `PTR_ERR`, which can hide bad-user-pointer vs allocation failures. `mes_userq_create_wptr_mapping()` pins the write-pointer BO with a TODO noting eviction-fence support is missing. `mes_userq_preempt()` busy-waits up to 2100 ms in microsecond polling. Hung-queue detection only supports the first 8 returned doorbells.
- Study notes: the file is the clearest consumer of `mes.funcs->add_hw_queue/remove_hw_queue/suspend_gang/resume_gang`, so it pairs well with `mes_v11_0.c` and `mes_v12_0.c`.
