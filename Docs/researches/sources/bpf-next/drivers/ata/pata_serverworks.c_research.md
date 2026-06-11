# Research: sources/bpf-next/drivers/ata/pata_serverworks.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_serverworks.c`
- Purpose: ServerWorks OSB4/CSB5/CSB6/HT1000 PATA driver with substantial chipset/revision/vendor-specific policy.
- Key symbols/config: `serverworks_cable_detect()` dispatches through `cable_detect[]`; `serverworks_osb4_filter()` disables UDMA for ATA disks on OSB4; `serverworks_csb_filter()` blacklists specific Seagate models from UDMA5; `serverworks_set_piomode()`/`serverworks_set_dmamode()` write several PCI config bytes/words; `serverworks_fixup_*()` modify bridge/IDE control registers and choose UDMA level by revision.
- Dependencies/integration: two libata personalities share most logic: OSB4 uses dumb BMDMA prep and smaller SHT, CSB uses normal BMDMA; `serverworks_init_one()` selects among four `ata_port_info` templates via PCI ID and fixup result.
- Risks/study notes: many undocumented/NDA-era register tweaks, `BUG()` if cable table lookup fails, and behavior changes based on subsystem vendor and bridge function; resume path reruns fixups, so these register writes are assumed volatile and essential.
