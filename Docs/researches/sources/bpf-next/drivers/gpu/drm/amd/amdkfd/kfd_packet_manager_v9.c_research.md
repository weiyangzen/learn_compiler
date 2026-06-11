# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c`
- Purpose: GFX9+/Aldebaran packet encoders for MAP_PROCESS, MAP_QUEUES, RUN_LIST, SET_RESOURCES, UNMAP_QUEUES, QUERY_STATUS, and dequeue-wait-count configuration.
- Important symbols/configuration: `pm_map_process_v9`, `pm_map_process_aldebaran`, `pm_runlist_v9`, `pm_set_resources_v9`, `pm_map_queues_v9`, `pm_config_dequeue_wait_counts_v9`, `pm_unmap_queues_v9`, `pm_query_status_v9`, plus exported `kfd_v9_pm_funcs` and `kfd_aldebaran_pm_funcs`.
- Dependencies: packet layout headers `kfd_pm4_headers_ai.h` and `kfd_pm4_headers_aldebaran.h`, PM4 opcode builder from VI, GC register masks, `build_dequeue_wait_counts_packet_info` callback from `kfd2kgd`, and process/device fields like `watch_points`, debug trap state, `enforce_isolation`, and XNACK chain flags.
- Integration role: backend selected by `pm_init` for SOC15+ devices; converts `qcm_process_device` and `queue` state into exact PM4/MES packet payloads consumed by firmware/HWS.
- Risks: many IP-version-specific branches, especially dequeue wait tuning and extended SDMA engine selection; `process_cnt` is forced to 1 when isolation cleaning is enabled; Aldebaran debug/watchpoint programming assumes the packet/watchpoint array shape matches `num_of_watch_points`.
- Study notes: `pm_map_queues_v9` is the key place where SDMA engine numbering diverges from VI, and `pm_config_dequeue_wait_counts_v9` is the only backend here that emits MMIO `WRITE_DATA`.
