# Research: sources/bpf-next/drivers/mfd/timberdale.h

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/timberdale.h`
**Purpose:** private constants for the Timberdale FPGA driver. **Key symbols:** firmware version requirements, control/MMIO offsets, IRQ indices, DMA channel numbers, PCI IDs. **Dependencies/integration:** consumed by `timberdale.c` to define resource windows, IRQ routing, and capability decoding. **Risks/study notes:** the child enumeration logic in `timberdale.c` is only understandable with these offsets and config bits in hand.
