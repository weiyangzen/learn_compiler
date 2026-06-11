# Research: sources/bpf-next/drivers/gpib/tnt4882/tnt4882_gpib.c

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/tnt4882/tnt4882_gpib.c`
- Purpose: main driver for NI TNT4882/NAT4882/NEC7210-compatible GPIB boards across PCI, ISA/ISA PnP, and optional PCMCIA transports, with accelerated FIFO paths for TNT-class hardware.
- Key symbols: `tnt4882_priv` wraps `nec7210_priv` plus MITE/PnP/IRQ state; low-level register access is handled by `tnt_readb()`/`tnt_writeb()` with NAT4882 paged-register support; accelerated data paths are `tnt4882_accel_read()` and `generic_write()`.
- Dependencies and integration: leans heavily on `nec7210` shared logic for baseline controller semantics, `mite` for PCI board discovery/mapping, Linux PCI/PnP/PCMCIA subsystems for bus attachment, and `tnt4882_registers.h` for TNT-specific registers/bits; many `gpib_interface` variants are registered to expose accel and non-accel board flavors.
- Hardware behavior: `tnt4882_init()` performs Turbo488 reset, 7210-mode selection, one-chip-mode setup, interrupt enabling, and initial holdoff; `tnt4882_internal_interrupt()` layers TNT ISR0/ISR3 processing on top of `nec7210_interrupt()`.
- Variant handling: PCI attachment chooses unused `mite_devices` entries and detects TNT5004 via `CSR`; ISA paths support TNT4882, NAT4882, and NEC7210 modes; PCMCIA support is compiled conditionally and reuses TNT4882-style I/O.
- Risks/study notes: several attach paths have visible resource-lifetime bugs or missing unwind, especially ISA/PCMCIA flows that request regions and map I/O but never assign `nec_priv->iobase`, so detach-time `release_region()`/reset checks can be skipped; `tnt4882_pci_probe()` is effectively a no-op, with actual PCI discovery happening later via `mite_init()` global scanning; PCMCIA code uses a single global `curr_dev`, so it is not obviously multi-card safe from the visible implementation.
