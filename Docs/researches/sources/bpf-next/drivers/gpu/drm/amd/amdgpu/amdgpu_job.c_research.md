# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c`
Implements GPU scheduler job allocation, submission, execution, timeout handling, and teardown. Key flows are `amdgpu_job_alloc*()`, `amdgpu_job_submit()`, backend ops (`prepare_job`, `run_job`, `timedout_job`, `free_job`), and coredump/reset behavior in `amdgpu_job_timedout()`.

Dependencies include DRM scheduler, fences, VMID management, IB allocation/scheduling, reset/recovery, XGMI hive coordination, and coredump infrastructure. Integration role is the submission core for rings across IPs. Risks/study notes: timeout recovery has many branches and side effects, `amdgpu_job_stop_all_jobs_on_sched()` is explicitly documented as racy/temporary, and resource freeing depends on fence initialization state, so lifetime bugs here would be subtle.
