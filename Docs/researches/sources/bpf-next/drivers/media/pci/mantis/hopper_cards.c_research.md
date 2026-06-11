# Research: sources/bpf-next/drivers/media/pci/mantis/hopper_cards.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/hopper_cards.c`
- Purpose: PCI driver for Hopper bridge boards, with probe/remove lifecycle and Hopper-specific IRQ handling.
- Important symbols: `hopper_irq_handler`, `hopper_pci_probe`, `hopper_pci_remove`, `hopper_pci_table`, `hopper_pci_driver`.
- Dependencies: mantis PCI/I2C/DMA/DVB/core helpers, CA handling via `mantis->mantis_ca`, Hopper board config from PCI ID `driver_data`.
- Integration role: board/module entry point that wires the generic mantis subsystems together for Hopper hardware.
- Risks: interrupt handler manually filters and clears multiple interrupt domains; probe unwind paths are staged and easy to regress; `schedule_work`/`queue_work` depend on side data like `mantis_ca` and `uart_work` already being initialized.
- Study notes: follow `driver_data` into `hopper_vp3028.c` to see how board config and frontend init get attached.
