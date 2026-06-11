# Research: sources/bpf-next/drivers/ata/pata_oldpiix.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_oldpiix.c`
PCI libata driver for early Intel PIIX controllers whose timings are shared per channel and must be reloaded on device switches. Important logic lives in `oldpiix_set_piomode()`, `oldpiix_set_dmamode()`, and `oldpiix_qc_issue()`, with `ap->private_data` tracking the currently programmed device so commands can reload timings lazily. It depends on PCI config-space access and libata BMDMA/SFF helpers; integration is through `ata_pci_bmdma_init_one()` with a single `pci_device_id` entry. Main risk is the hardware model itself: shared channel timings mean master/slave command interleaving is timing-sensitive, and correctness relies on libata always routing command issue through `oldpiix_qc_issue()`.
