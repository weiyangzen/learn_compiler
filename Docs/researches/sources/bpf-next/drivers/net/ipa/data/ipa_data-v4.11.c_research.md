# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.11.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.11.c`
- Purpose: IPA v4.11 configuration block, exposing `ipa_data_v4_11` and the platform-specific resource/memory/channel topology for this generation.
- Important symbols/configuration: Single-master QSB config with `max_reads_beats`; AP command/AP LAN/AP modem endpoint tuples plus modem peers; resource groups include `DST_DRB_IP`; RX modem buffer grows to `32768`; memory map adds `AP_HEADER`, `NAT_TABLE`, quota/tethering/drop stats, and `END_MARKER`.
- Dependencies/integration: Same config headers as other data files; `ipa_gsi_endpoint_data[]` drives `gsi_init()` channel creation, while `ipa_mem_data` and `ipa_resource_data` inform IPA-local memory programming and resource QoS setup.
- Risks: Resource and endpoint group names imply semantic partitioning not enforced here; large memory table is pure offset/size data with no runtime validation in this file; omission of `backward_compat` means behavior relies on later generic code paths only.
- Study notes: Compared with v4.7/v4.9, this keeps the later v4-style memory layout but uses `DST_UL_DL_DPL`/`DST_DRB_IP` grouping and a 60 MHz core clock.
