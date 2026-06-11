# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/Makefile

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/Makefile`
- Purpose: build definition for the MIPI I3C HCI driver family.
- Important symbols/config: `mipi-i3c-hci-y` aggregates `core.o`, capability parsing, PIO/DMA backends, command-format versions, DAT/DCT helpers, and quirk handling; PCI support builds separately as `mipi-i3c-hci-pci.o`.
- Dependencies: `CONFIG_MIPI_I3C_HCI` and `CONFIG_MIPI_I3C_HCI_PCI`.
- Integration role: indicates the HCI implementation is modularized by transport mode and spec-version helpers rather than being a single monolithic source file.
- Risks: no runtime logic visible here, but the object split suggests significant internal ABI coupling between HCI subcomponents.
- Study notes: this Makefile is the only visible HCI artifact in the prompt, so it mainly serves as a roadmap for where HCI functionality is partitioned.
