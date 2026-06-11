# Research: sources/bpf-next/drivers/uio/uio_aec.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio_aec.c`
- Purpose: UIO PCI driver for an Adrienne Electronics time-code card using port-style access semantics over mapped PCI BAR space.
- Important symbols/config: AEC vendor/device IDs, register offsets like `INT_ENABLE_ADDR`, `INT_MASK_ADDR`, and `MAILBOX`; interrupt handler `aectc_irq()`.
- Dependencies: PCI core, UIO core, ioread/iowrite, shared IRQ support.
- Integration role: probe maps BAR0, fills `uio_info.port[0]` and IRQ handler, enables board interrupts, and registers with UIO.
- Risks: driver exposes I/O-port-like device behavior through UIO with minimal kernel-side validation; failure paths collapse to `-ENODEV` broadly; interrupt handling assumes application clears board state in a device-specific way.
- Study notes: small example of a classic device-specific UIO wrapper.
