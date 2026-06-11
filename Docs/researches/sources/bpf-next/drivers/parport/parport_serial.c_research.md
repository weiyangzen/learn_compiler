# Research: sources/bpf-next/drivers/parport/parport_serial.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_serial.c`
- Purpose: PCI multi-I/O combiner for cards that expose both serial and parallel functions from one PCI function, registering parport ports through `parport_pc_probe_port()` and serial ports through `8250_pci`.
- Important symbols/config: `cards[]` describes parallel BAR geometry; `pci_parport_serial_boards[]` describes serial geometry for `pciserial_init_ports()`. `netmos_parallel_init()` mutates `numports` based on device/subsystem IDs for NetMos boards.
- Dependencies/integration: depends on `parport_pc` as the parallel backend and `8250_pci` as the serial backend. `parport_serial_pci_probe()` enables the device, registers parport ports first, then serial ports, and stores both under one `parport_serial_private`.
- Risks/study notes: suspend/resume only forwards power-management callbacks to the serial side and leaves a `FIXME` for parport state. IRQ handling assumes vector 0 from `pci_irq_vector(dev, 0)` is the right shared interrupt for all parallel ports on the board.
