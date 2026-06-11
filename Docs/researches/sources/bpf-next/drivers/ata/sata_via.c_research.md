# Research: sources/bpf-next/drivers/ata/sata_via.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_via.c`
Purpose: board-family driver for several VIA SATA controllers, including mixed SATA/PATA layouts and a special vt8251 master/slave SATA presentation. Important symbols/config: per-board port ops (`vt6420_sata_ops`, `vt6421_sata_ops`, `vt6421_pata_ops`, `vt8251_ops`), module parameter `vt6420_hotplug`, `svia_priv.wd_workaround`, vt8251 SCR emulation via PCI config space, and controller-wide `svia_configure()`. Dependencies/integration: combines `ata_pci_bmdma_prepare_host()` or custom BAR setup with libata, uses hotplug-aware IRQ wrapper `vt642x_interrupt()` on some boards, and mixes SATA plus PATA port infos on `vt6421`. Risks: vt6420 SCRs are considered unsafe and only touched in the tightly controlled `vt6420_prereset()` path, the WD FIFO workaround slows transfers and is dynamically enabled on vt6421 after a specific `SCR_ERROR`, and hotplug detection piggybacks on otherwise unhandled interrupts. Study notes: vt6421 is genuinely hybrid (two SATA + one PATA port), while vt8251 models four SATA devices as master/slave pairs and initializes slave links explicitly.
