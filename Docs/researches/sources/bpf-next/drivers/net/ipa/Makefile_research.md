# Research: sources/bpf-next/drivers/net/ipa/Makefile

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ipa/Makefile`
- Purpose: Build manifest for the Qualcomm IPA driver and its per-version data/register backends.
- Important symbols/config: `IPA_REG_VERSIONS`, `GSI_REG_VERSIONS`, and `IPA_DATA_VERSIONS` drive generated object lists; `ipa-y` aggregates core transport/control files plus versioned `reg/` and `data/` objects into `ipa.o`.
- Dependencies/integration: Build composition shows the IPA driver is split into generic logic (`ipa_main`, `gsi`, `ipa_qmi`, etc.) and version-specific tables/regs selected at compile time.
- Risks/study notes: Version lists are a maintenance hotspot; missing a new version in one list but not the others would produce incomplete support even if source files exist.
