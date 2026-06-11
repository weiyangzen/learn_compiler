# Research: sources/bpf-next/drivers/comedi/drivers/amplc_pci263.c

Source group: `group-001202-571f40aaadfc`
Grouped report: `Docs/researches/groups/group-001202-571f40aaadfc_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_pci263.c`
- Purpose: Minimal Comedi PCI driver for the Amplicon PCI263 relay board. It exposes one 16-bit digital-output subdevice whose bits map directly to relay states.
- Important symbols/config: only two hardware registers (`PCI263_DO_0_7_REG`, `PCI263_DO_8_15_REG`); `pci263_do_insn_bits()` updates hardware from `s->state` and returns the cached state; `pci263_auto_attach()` sets up the single subdevice and seeds `s->state` from hardware.
- Integration role: the file is self-contained aside from Comedi PCI helpers. It attaches via BAR2, allocates one `COMEDI_SUBD_DO`, and supports readback through the cached/output register state.
- Dependencies: Comedi PCI core and the generic DIO helper `comedi_dio_update_state()`.
- Risks/study notes: there is no IRQ path, no explicit reset, and no direction control because the hardware is output-only. Initial state is read from the board registers, which is useful for preserving relay state across driver load, but it also means any stale hardware state becomes the software baseline.
