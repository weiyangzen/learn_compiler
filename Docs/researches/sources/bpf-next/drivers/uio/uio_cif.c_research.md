# Research: sources/bpf-next/drivers/uio/uio_cif.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio_cif.c`
- Purpose: UIO PCI driver for Hilscher CIF Profibus/DeviceNet cards behind a PLX9030 bridge.
- Important symbols/config: PLX interrupt CSR offset `PLX9030_INTCSR`; device naming based on PCI subdevice IDs; interrupt handler disables the PLX interrupt source.
- Dependencies: PCI core, UIO core, PCI BAR mapping.
- Integration role: exposes BAR0 and BAR2 as UIO memory regions and lets userspace own the device once interrupts are masked/acknowledged.
- Risks: only BAR0 gets `internal_addr`; BAR2 is exported as physical memory only; interrupt acknowledge is minimal and device-specific userspace must restore state.
- Study notes: compare with `uio_aec.c` to see the standard “mask IRQ in kernel, do everything else in userspace” model.
