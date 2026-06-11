# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_main.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_main.h`
Purpose: shared PF driver definitions and central state model. Key symbols/config: PCI/device IDs, queue/MMIO limits, `struct octep_hw_ops`, mailbox structs, `struct octep_ioq_vector`, link/offload enums, and the large `struct octep_device` that owns queue arrays, MSI-X state, mailbox state, control mailbox state, and work items; `OCTEP_PCI_WIN_READ/WRITE` provide indirect CSR access. Dependencies/integration: includes `octep_tx.h`, `octep_rx.h`, and `octep_ctrl_mbox.h`, and exposes the interfaces that `octep_main.c` and chip-specific setup code consume. Risks/study notes: this header is the ownership map for the PF driver, but locking/lifetime rules are implicit rather than encoded in types, so queue/work/mailbox interactions need careful cross-reading.
