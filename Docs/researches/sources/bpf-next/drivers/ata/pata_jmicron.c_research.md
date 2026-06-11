# Research: sources/bpf-next/drivers/ata/pata_jmicron.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_jmicron.c`
Very small PCI driver for JMicron controllers in non-AHCI IDE mode, mainly concerned with mapping logical libata ports onto firmware-configured physical PATA/SATA resources.

- Important symbols: `jmicron_pre_reset()` reads config dwords `0x40` and `0x80` to determine whether each libata port corresponds to PATA0, PATA1, or a SATA mapping, whether channels are swapped, and what cable type to report.
- Integration role: beyond custom `prereset`, it uses stock `ata_bmdma_port_ops` and `ata_pci_bmdma_init_one()` with a generic PIO4/MWDMA2/UDMA5 capability set.
- Device matching: matches any JMicron PCI IDE-class device, not specific device IDs.
- Risks/study notes: behavior depends heavily on BIOS/firmware mapping decisions; the file explicitly says it assumes that policy has already been decided outside the driver.
