# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.5.1.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.5.1.c`
- Purpose: Static SoC description for IPA v3.5.1, exporting `ipa_data_v3_5_1` with endpoint, resource, memory, QSB, and power tables consumed at probe/setup time.
- Important symbols/configuration: `enum ipa_resource_type`, `enum ipa_rsrc_group_id`, `ipa_qsb_data[]`, `ipa_gsi_endpoint_data[]`, `ipa_resource_{src,dst}[]`, `ipa_mem_local_data[]`, `ipa_power_data`, and final `const struct ipa_data ipa_data_v3_5_1`.
- Dependencies/integration: Builds against `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, `ipa_version.h`; endpoint entries bind IPA endpoint names to `(EE, channel_id, endpoint_id)` plus GSI ring sizes and IPA endpoint config such as `resource_group`, checksum/qmap, aggregation, and DMA command path.
- Risks: Hard-coded resource-group indices must stay aligned with endpoint `.config.resource_group`; memory offsets/canary counts are ABI-like hardware contracts; `backward_compat` bits are version-specific and easy to regress; `.limits[1]` in `ipa_resource_dst[]` is positional rather than symbolic.
- Study notes: This is an older layout with two QSB masters, explicit backward-compat flags, smaller SMEM/IMEM, `MODEM_LAN_TX` present, and per-version memory map differences that later files steadily expand.
