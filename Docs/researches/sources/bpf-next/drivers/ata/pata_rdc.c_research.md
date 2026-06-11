# Research: sources/bpf-next/drivers/ata/pata_rdc.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_rdc.c`
PCI libata driver for later RDC PATA controllers, with cable detection based on a saved IOCFG register snapshot and shared timing programming protected by `rdc_lock`. Key routines are `rdc_pata_cable_detect()`, `rdc_pata_prereset()`, `rdc_set_piomode()`, `rdc_set_dmamode()`, and host-private state `struct rdc_host_priv` saved/restored across remove. It depends on PCI config-space timing registers, libata BMDMA32 ops, and two RDC PCI IDs; integration uses `ata_pci_bmdma_prepare_host()` then `ata_pci_sff_activate_host()`. Risks/study notes: correctness depends on BIOS-initialized IOCFG cable bits and careful serialized updates of shared timing registers, and the restore-on-remove behavior assumes no other agent modified IOCFG after probe.
