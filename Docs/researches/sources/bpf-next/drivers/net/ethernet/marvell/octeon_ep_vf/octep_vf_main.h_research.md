# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.h`
Purpose: shared VF driver definitions and central device state. Key symbols/config: VF PCI IDs, queue/MMIO limits, `struct octep_vf_hw_ops`, mailbox structs, link-info structs, firmware-info struct, and `struct octep_vf_device` containing queue arrays, MSI-X state, mailbox state, negotiated mailbox version, and hardware stats. Dependencies/integration: includes `octep_vf_tx.h`, `octep_vf_rx.h`, and `octep_vf_mbox.h`, and provides CSR access macros used across VF code. Risks/study notes: this is the VF ownership map; the fixed mailbox receive buffer sizing and broad mutable device struct are the main state-coordination hotspots visible here.
