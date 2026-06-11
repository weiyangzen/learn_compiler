# Research: sources/bpf-next/include/linux/platform_data/ata-pxa.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/ata-pxa.h`
Board-data contract for the PXA PATA driver. `struct pata_pxa_pdata` describes DMA DREQ pin, register shift, and IRQ flags. Integration is low-level and hardware-bound; a wrong `reg_shift` would break register addressing across the driver.
