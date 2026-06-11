# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_main.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_main.c`
- Purpose: PF PCI driver bring-up, interrupt registration, SR-IOV control, and teardown.
- Important symbols: `otx_cpt_probe/remove`, `otx_cpt_sriov_configure`, `otx_cpt_device_init`, mailbox IRQ registration helpers.
- Dependencies: PF common/header state, hardware register definitions, PCI/MSI-X/DMA APIs, and engine-group helpers from `otx_cptpf_ucode.c`.
- Integration role: initializes hardware, determines PF type from subsystem/BIST/core counts, exposes VFs, and locks engine-group config once SR-IOV is enabled.
- Risks: `otx_cpt_disable_all_cores()` is called in both init and remove, so any bug there affects device availability; PF type detection assumes one of AE or SE counts is zero; SR-IOV enable path auto-creates default engine groups.
- Study notes: this file is control-plane only; actual mailbox semantics and engine-group mechanics live elsewhere.
