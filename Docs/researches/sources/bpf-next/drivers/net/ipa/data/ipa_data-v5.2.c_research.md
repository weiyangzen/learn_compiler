# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.2.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.2.c`
- Purpose: IPA v5.2 SoC description; a leaner v5 resource model exported as `ipa_data_v5_2`.
- Important symbols/configuration: Resource groups collapse to UL/DL/URLLC and UL/DL/DRB_IP on destination side; QSB is DDR-only with `13/13/0`; endpoint list remains seven entries but channel/endpoint IDs differ from v5.0/v5.5; memory map keeps v5-style tables but shifts offsets and omits deprecated IMEM fields.
- Dependencies/integration: Consumed through the same `ipa_data` interface; `ipa_mem_data` here only supplies `smem_size`, implying IMEM address/size must come from DT or another path as noted in `ipa_data.h`.
- Risks: Removing `imem_addr/imem_size` from this table raises dependence on external DT correctness; `DST_UNUSED_1` exists as a positional placeholder; contributor/date metadata changed, so backports/merges may need extra scrutiny.
- Study notes: Compare this against v5.0 and v5.5 to see what is stable in v5.x: same ULSO resource type and `modem_route_count = 11`, but a simpler resource-group topology and smaller memory footprint than v5.0.
