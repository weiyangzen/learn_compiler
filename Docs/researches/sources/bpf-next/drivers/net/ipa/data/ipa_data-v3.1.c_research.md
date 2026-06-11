# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.1.c

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.1.c`
- Purpose: Static SoC description for IPA v3.1, defining endpoint topology, resource-group limits, local memory layout, interconnect budgets, and power/QSB data.
- Important symbols/config: `ipa_gsi_endpoint_data[]` maps logical IPA endpoints to GSI EE/channel/endpoint IDs and per-endpoint config; `ipa_resource_src[]` / `ipa_resource_dst[]` encode hardware resource minima/maxima; `ipa_mem_local_data[]` lays out IPA-resident memory regions; `ipa_data_v3_1` is the exported descriptor.
- Dependencies/integration: Consumed by generic IPA core code through `struct ipa_data`; depends on shared enums/structs from `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`.
- Risks/study notes: This is effectively board/silicon ABI data, not algorithmic code; correctness hinges on exact hardware values. Endpoint direction/resource-group assignments and memory offsets are especially important because higher layers assume they are authoritative.
