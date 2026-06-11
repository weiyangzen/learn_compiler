# Research: sources/bpf-next/drivers/comedi/drivers/comedi_parport.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/comedi_parport.c`
- Purpose: legacy manual-attach Comedi driver for a standard PC parallel port, exposing data/status/control registers as DIO/DI/DO subdevices and optional IRQ-driven trigger events.
- Important symbols/configuration: base I/O and optional IRQ are attach options. Register handling is split across `PARPORT_DATA_REG`, `PARPORT_STATUS_REG`, and `PARPORT_CTRL_REG`; IRQ mode uses a fourth pseudo-DI subdevice with `SDF_CMD_READ`.
- Dependencies: Comedi core, Linux port I/O and IRQ APIs.
- Integration role: simple software wrapper around a standard printer port. `parport_attach()` requests a 3-byte region, optionally grabs an IRQ, allocates 3 or 4 subdevices, and initializes port state to zero.
- Risks: interrupt subdevice does not report actual pin state; it just writes a zero sample to wake readers on pin-10 interrupts. Direction switching for the data register depends on bidirectional mode support via `PARPORT_CTRL_BIDIR_ENA`. No filtering/debouncing.
- Study notes: useful as an example of a small command-capable DI driver. `parport_intr_cmdtest()` shows minimal Comedi trigger validation for external-trigger wakeups.
