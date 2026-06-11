# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c`
- Purpose: core queue scheduling engine. It abstracts two execution modes: software scheduling (`NO_HWS`) and hardware scheduling (`HWS`/CPSCH), with a third branch for MES-backed queue management on newer ASICs.
- Important symbols: `device_queue_manager_init/uninit`; queue lifecycle `create_queue_*`, `destroy_queue_*`, `update_queue`; process lifecycle `register_process`, `unregister_process`, `process_termination_*`; eviction/restore `evict_process_queues_*`, `restore_process_queues_*`; scheduler control `start_*`, `stop_*`, `halt_cpsch`, `unhalt_cpsch`; resource allocators `allocate_vmid`, `allocate_doorbell`, `allocate_hqd`, `allocate_sdma_queue`; runlist/unmap path `map_queues_cpsch`, `unmap_queues_cpsch`, `execute_queues_cpsch`.
- Dependencies/configuration: depends on `mqd_manager` implementations, `packet_manager`, MES APIs, amdgpu reset-domain locking, SDMA reset helpers, `kfd_dbg_*` debug hooks, and generation-specific `asic_ops`. Global tunables like `sched_policy`, `max_num_of_queues_per_device`, `queue_preemption_timeout_ms`, `halt_if_hws_hang`, and `hws_gws_support` shape behavior.
- Integration role: every KFD node gets one DQM. It is where process VMIDs are bound, queue MQDs are created/loaded, runlists are submitted, debug queues are inserted, and hangs are detected/reset-signaled back to higher layers.
- Risks: heavy state machine complexity across `is_active`, `is_evicted`, `is_suspended`, `sched_running`, `sched_halt`, `active_runlist`, and MES vs non-MES branches. Lock choreography mixes `dqm_lock`, process mutexes, wait queues, and `adev->reset_domain->sem`; mistakes here would produce deadlocks or stale queue state. Recovery paths often continue after partial failure to preserve consistency, which makes error semantics subtle.
- Study notes: the file is easier to follow if split into five themes: resource accounting, no-HWS path, CPSCH path, MES path, and debug/reset support. `increment_queue_count`/`decrement_queue_count` drive many higher-level decisions.
