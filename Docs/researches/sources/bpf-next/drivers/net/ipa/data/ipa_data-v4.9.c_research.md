# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.9.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.9.c`
- Purpose: IPA v4.9 configuration, bridging the larger v4 memory layout with more explicit DMA/UC/DRB resource partitions.
- Important symbols/configuration: Resource groups add `SRC_DMA`, `SRC_UC_RX_Q`, `DST_DMA`, `DST_UC`, `DST_DRB_IP`; endpoint list resembles v4.7/v4.11 but IDs/channels change; resource tables are much larger for UL/DL (`descriptor_buff = 38`, `ack = 30`) and add destination data sectors for DRB IP.
- Dependencies/integration: Channel/event sizing and endpoint roles are consumed by `gsi_init()`; resource partitions likely back multiple traffic classes that IPA setup code programs through generic `ipa_resource_data`.
- Risks: More groups mean more index coupling between tables and endpoint configs; `max_reads = 0` means “hardware max” rather than literal zero, so callers must respect version semantics; there is a stray blank entry formatting in interconnect data but no functional issue visible here.
- Study notes: v4.9 looks like the resource-model precursor to v5.x: explicit DMA/UC/DRB buckets and the same general v4.5 memory organization, but still `modem_route_count = 8` and no ULSO resource type.
