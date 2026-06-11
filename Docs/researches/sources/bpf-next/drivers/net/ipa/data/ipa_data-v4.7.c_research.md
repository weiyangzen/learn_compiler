# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.7.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.7.c`
- Purpose: IPA v4.7 platform data, similar operationally to v4.11 but with a simplified resource-group model and different bandwidth/clock annotations.
- Important symbols/configuration: One source and one destination group only, single DDR QSB entry, seven endpoint definitions, v4.11-like memory map with NAT/quota/tether/drop stats, and `ipa_power_data` with a comment about downstream disagreement on clock rate.
- Dependencies/integration: `ipa_data_v4_7` plugs into generic IPA/GSI setup via `ipa_data.h`; endpoint/channel metadata shapes GSI ring sizing and endpoint feature flags such as checksum/qmap/filter support.
- Risks: The `core_clock_rate` comment explicitly documents ambiguity between downstream DT/code values; resource tables are very tight fixed allocations (`8/8/18/2/15`, `7/2`) so hardware assumptions are encoded in constants rather than derived.
- Study notes: This is structurally close to v4.11, but without `DST_DRB_IP` or extra source groups; good comparison point for how much complexity later resource partitioning adds without changing the general GSI endpoint model.
