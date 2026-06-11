# Research: sources/bpf-next/drivers/net/ipa/ipa_version.h

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_version.h`
- Purpose: central hardware-version enum for IPA/GSI generation selection plus execution-environment IDs.
- Important symbols: `enum ipa_version` spans IPA 3.0 through 5.5; `IPA_VERSION_COUNT` is sentinel-only. `enum gsi_ee_id` names AP, modem, microcontroller, and TZ execution environments.
- Integration: version comparisons drive register-map choice and behavioral forks throughout IPA code, especially around hashed tables and register layout.
- Risk/study note: comments state `ipa_version_string()` must be updated when adding versions, implying external table-driven coupling not shown here.
