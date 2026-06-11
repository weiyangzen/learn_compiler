# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_ai.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_ai.h`
- Purpose: GFX9+/AI PM4/MES packet struct and enum definitions.
- Important symbols/configuration: packet structs for `pm4_mes_set_resources`, `pm4_mes_runlist`, `pm4_mes_map_process`, `PM4_MES_MAP_PROCESS_VM`, `pm4_mes_map_queues`, `pm4_mes_query_status`, `pm4_mes_unmap_queues`, `pm4_mec_release_mem`, and `pm4_mec_write_data_mmio`; enums define queue types, engine selectors, unmap actions, and write-data semantics.
- Dependencies: no code logic; consumed directly by `kfd_packet_manager_v9.c`.
- Integration role: this is the binary contract between KFD software packet encoders and AI-family firmware/HWS parsers.
- Risks: field widths differ materially from VI, including doorbell offsets, extended engine selectors, and XNACK-related fields; any struct drift would silently corrupt packet programming.
- Study notes: `pm4_mec_write_data_mmio` is only relevant because v9 dequeue wait tuning writes MMIO through PM4 rather than CPU-side register writes.
