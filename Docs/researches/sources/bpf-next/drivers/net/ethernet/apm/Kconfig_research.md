# Research: sources/bpf-next/drivers/net/ethernet/apm/Kconfig

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/Kconfig`
- Purpose: top-level vendor menu fan-out for APM Ethernet drivers.
- Important symbols/config: includes `xgene/Kconfig` and `xgene-v2/Kconfig`; no local symbols are declared here.
- Dependencies/integration: this file only controls Kconfig inclusion order for the two APM driver families.
- Risks/study notes: minimal logic here; the real dependency semantics live in the included subdirectories.
