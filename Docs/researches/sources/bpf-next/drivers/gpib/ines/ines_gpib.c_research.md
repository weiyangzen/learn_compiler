# Research: sources/bpf-next/drivers/gpib/ines/ines_gpib.c

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/ines/ines_gpib.c`
Full Ines driver supporting PCI, ISA, and optional PCMCIA boards, with accelerated and unaccelerated `gpib_interface` variants built on `nec7210`; key pieces are `ines_accel_read()`, `ines_accel_write()`, `ines_interrupt()`, `ines_common_pci_attach()`, and `ines_online()`. Dependencies include PCI/PCMCIA core APIs, bridge headers (`plx9050`, `amcc5920`, `quancom_pci`), and the exported `nec7210_*` library. Visible risks: attach error paths frequently leak allocated resources, `ines_pci_detach()` appears to disable interrupts only for some chip cases and the AMCC branch writes a PLX register path, `ines_pci_interface` and `ines_pci_accel_interface` are effectively duplicates, and PCMCIA support uses a single global `curr_dev`, limiting multi-card handling.
