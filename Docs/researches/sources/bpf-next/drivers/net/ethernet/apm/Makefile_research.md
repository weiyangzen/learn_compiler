# Research: sources/bpf-next/drivers/net/ethernet/apm/Makefile

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/Makefile`
- Purpose: top-level build dispatch for APM Ethernet drivers.
- Important symbols/config: `CONFIG_NET_XGENE` builds `xgene/`, `CONFIG_NET_XGENE_V2` builds `xgene-v2/`.
- Dependencies/integration: ties Kconfig symbols to subdirectory objects.
- Risks/study notes: no functional logic; useful as the entry point for build graph tracing.
