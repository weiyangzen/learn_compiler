# Research: sources/bpf-next/drivers/net/ipa/ipa_data.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_data.h`
- Purpose: Shared schema for all per-version IPA/GSI configuration tables in `data/ipa_data-v*.c`.
- Important symbols/configuration: QSB, channel, endpoint, resource, memory, interconnect, power, and top-level `struct ipa_data` definitions, plus `IPA_RESOURCE_GROUP_MAX`, QSB master IDs, and extern declarations for every exported version table.
- Dependencies/integration: Included by both configuration producers (`ipa_data-v*.c`) and consumers (`gsi.c`, IPA setup code); endpoint configuration schema directly feeds GSI channel initialization and IPA endpoint programming.
- Risks: Many fields are “indexed by enum position” contracts rather than named associations; deprecated IMEM fields still exist for backward compatibility; comments note semantic constraints such as power-of-two ring sizes and version-specific QSB fields.
- Study notes: This header is the key to reading every `ipa_data-v*.c` file: those files are just populated instances of these structs, with version-specific constants and array shapes.
