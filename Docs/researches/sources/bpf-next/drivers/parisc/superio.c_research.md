# Research: sources/bpf-next/drivers/parisc/superio.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/superio.c`
- Purpose: support for the NS87560 Super I/O complex on some PA-RISC workstations, mainly to bootstrap legacy IRQ routing and expose serial/parallel functionality.
- Important symbols/config:
  `superio_init()` is a `PCI_FIXUP_FINAL` hook that programs PCI config space, initializes the cascaded 8259 PICs, enables the USB regulator, and installs the shared parent IRQ handler.
  `superio_interrupt()` polls PIC1, identifies the active local IRQ, dispatches with `generic_handle_irq()`, and EOIs PIC1.
  `superio_fixup_irq()` maps SuperIO functions to internal legacy IRQ numbers and records function-1/function-2 devices for later init.
  `superio_serial_init()` and `superio_parport_init()` register 8250 and parport-PC devices using BARs discovered from function 1.
  `superio_fixup_pci()` forces native mode on function-0 IDE.
- Dependencies:
  PCI fixup mechanism, 8250 serial core, parport PC core, PA-RISC IRQ layer, low-level I/O port access.
- Integration role: early board-specific glue enabling the non-standard interrupt topology where multiple legacy blocks route through the legacy I/O function instead of PCI-spec-compliant INTx delivery.
- Risks:
  the code explicitly calls the chip “horrid” and relies on undocumented config registers;
  IRQ routing is non-standard and manually programmed;
  several failure paths use `BUG()` rather than graceful degradation.
- Study notes:
  initialization order matters: PIC programming must happen before USB/IDE children rely on interrupts;
  the actual PCI driver’s `probe` mostly defers to other subsystem drivers after the fixups have established IRQ routing.
