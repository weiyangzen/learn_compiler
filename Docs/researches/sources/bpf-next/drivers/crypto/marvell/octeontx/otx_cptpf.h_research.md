# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf.h`
- Purpose: PF device-private definitions.
- Important symbols: `struct otx_cpt_device`, `otx_cpt_mbox_intr_handler()`, `otx_cpt_disable_all_cores()`.
- Dependencies: PCI/device types and engine-group metadata from `otx_cptpf_ucode.h`.
- Integration role: central PF state object shared across probe, mailbox, and microcode/engine-group management.
- Risks: PF state mixes MMIO base, SR-IOV accounting, and engine-group ownership, so teardown ordering is important.
