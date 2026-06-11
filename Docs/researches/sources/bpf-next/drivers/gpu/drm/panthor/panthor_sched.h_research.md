# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.h`
- Purpose: exported scheduler/group/job API for the rest of the Panthor driver.
- Important symbols:
  - Group lifecycle and state queries: `panthor_group_create/destroy/get_state`, pool create/destroy.
  - Job lifecycle: `panthor_job_create/get/put`, `panthor_job_vm()`, `panthor_job_update_resvs()`.
  - Scheduler lifecycle and reset/PM hooks: `panthor_sched_init/unplug/pre_reset/post_reset/suspend/resume`.
  - Event bridges: `panthor_sched_report_mmu_fault()`, `panthor_sched_report_fw_events()`, `panthor_sched_prepare_for_vm_destruction()`.
  - Accounting helpers: `panthor_fdinfo_gather_group_mem_info()`, `panthor_fdinfo_gather_group_samples()`.
- Integration role:
  - Shared surface between ioctl/device code and the large scheduler implementation.
- Study notes:
  - The API makes the split clear: group management is userspace-facing, while scheduler suspend/reset/event entry points are device-internal.
