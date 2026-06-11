# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-regs.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-regs.h`
- Purpose: common IPU6 subsystem register offsets and assorted hardware constants spanning ISYS, PSYS, MMU, SPC, DMA AB, and remapping flags.
- Key symbols/config: subsystem offsets, MMU stream-ID register offsets, top-level ISYS/PSYS IRQ registers, SPC status bits, no-remapping constants for S2M/CSI BE, and DMA AB group register locations.
- Dependencies/integration/risks: shared broadly across PCI core, MMU, and ISYS logic; incorrect constants would break register programming across multiple blocks; some definitions overlap conceptually with buttress/CSI headers, so study consumers to see which namespace is authoritative for a given block.
