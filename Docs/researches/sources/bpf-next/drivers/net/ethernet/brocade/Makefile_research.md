# Research: sources/bpf-next/drivers/net/ethernet/brocade/Makefile

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/Makefile`
- Purpose: top-level make hook for the Brocade Ethernet subtree.
- Key symbols/config: `obj-$(CONFIG_BNA) += bna/`.
- Dependencies/integration: build inclusion is entirely driven by `CONFIG_BNA`; actual object composition is delegated to the `bna/` subdirectory.
- Risks/study notes: minimal, but this confirms there is only one visible BR-series driver in this subset.
