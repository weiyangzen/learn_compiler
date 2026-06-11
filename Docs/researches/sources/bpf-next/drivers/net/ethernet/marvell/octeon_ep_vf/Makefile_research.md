# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/Makefile

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/Makefile`
Purpose: VF driver build composition. Key symbols/config: module target `octeon_ep_vf.o` and object list `octep_vf_main.o`, `octep_vf_cn9k.o`, `octep_vf_cnxk.o`, `octep_vf_tx.o`, `octep_vf_rx.o`, `octep_vf_mbox.o`, `octep_vf_ethtool.o`. Dependencies/integration: ensures both chip families and mailbox/data-path pieces are always linked when `CONFIG_OCTEON_EP_VF` is enabled. Risks/study notes: object list shows the VF driver is self-contained and chip-dispatched at runtime rather than via separate configs.
