# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_sriov.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_sriov.c`
Purpose: PF SR-IOV mode switching and PF resource reconfiguration. Important symbols: `num_vfs_valid()`, `num_vfs_to_mode()`, `vf_mode_to_nr_queues()`, `nitrox_sriov_enable()/disable()/configure()`, PF cleanup/reinit helpers. Dependencies: PCI SR-IOV API, PF interrupt/common init, mailbox setup, core-mode hardware config via HAL. Integration role: transitions device between normal PF crypto service and VF-serving mode; when enabling VFs it tears down PF crypto resources, installs SR-IOV interrupts/mailbox, and programs core VF mode. Risks/study notes: valid VF counts are hard-coded to 16/32/64/128; PF availability is fully dropped in SR-IOV mode; failure recovery tries to reinitialize PF after clearing flags, so partial-init paths are important.
