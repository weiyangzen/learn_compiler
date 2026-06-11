# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.h

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.h`
- Purpose: public interface and shared state for the device queue manager subsystem.
- Important symbols: `struct device_queue_manager_ops`, `struct device_queue_manager_asic_ops`, `struct device_queue_manager`, `struct dqm_detect_hang_info`; helpers `dqm_lock/dqm_unlock`, `read_sdma_queue_counter`, `update_dqm_wait_times`; constants `VMID_NUM`, `KFD_MES_PROCESS_QUANTUM`, `KFD_MES_GANG_QUANTUM`.
- Dependencies/configuration: includes `kfd_priv.h` and `kfd_mqd_manager.h`, so it sits at the boundary between generic KFD process/device state and per-ASIC MQD programming.
- Integration role: central contract that lets generic code call into scheduler mode implementations and per-generation ASIC hooks without knowing the exact backend.
- Risks: `dqm_lock` saves `memalloc_noreclaim` state into a single `saved_flags` field on the DQM object, so the locking model assumes non-nested ownership. The header also exposes many mutable counters/flags that are easy to misuse without holding `dqm_lock`.
- Study notes: understanding this struct layout pays off before reading the `.c` file; most control flow is just choosing which `ops` or `asic_ops` slot to invoke.
