# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_vi.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_vi.h`
- Purpose: VI-era PM4/MES packet struct and enum definitions.
- Important symbols/configuration: `PM4_MES_TYPE_3_HEADER`, `pm4_mes_set_resources`, `pm4_mes_runlist`, `pm4_mes_map_process`, `pm4_mes_map_queues`, `pm4_mes_query_status`, `pm4_mes_unmap_queues`, `pm4_mec_release_mem`, and `CACHE_FLUSH_AND_INV_TS_EVENT`.
- Dependencies: consumed by `kfd_packet_manager_vi.c`.
- Integration role: defines the exact word/bit layout for VI packet encoders and therefore the firmware-facing ABI for those commands.
- Risks: doorbell offsets are narrower than later generations, `ib_base_hi` is split differently, and enum namespaces differ from AI; mixing these layouts with AI builders would be catastrophic.
- Study notes: the VI header is also where the older `RELEASE_MEM` encoding lives, including the `atc` bit used by `pm_release_mem_vi`.
