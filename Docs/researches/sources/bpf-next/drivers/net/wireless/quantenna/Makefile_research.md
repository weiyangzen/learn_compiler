# Research: sources/bpf-next/drivers/net/wireless/quantenna/Makefile

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/Makefile`
- Purpose: top-level build hook for Quantenna subtree.
- Important symbols/config: `obj-$(CONFIG_QTNFMAC) += qtnfmac/`.
- Dependencies/integration: pulls in the common/fullmac subtree when enabled.
- Risks/study notes: trivial build glue.
