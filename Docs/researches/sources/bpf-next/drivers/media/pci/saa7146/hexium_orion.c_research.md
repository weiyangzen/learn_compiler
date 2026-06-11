# Research: sources/bpf-next/drivers/media/pci/saa7146/hexium_orion.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7146/hexium_orion.c`
Companion SAA7146 board driver for Hexium Orion/HV-PCI6 hardware, using a Philips SAA7110 decoder with per-input register scripts and a probe path that detects old boards via live I2C reads. Core symbols are `hexium_saa7110`, `hexium_input_select`, `hexium_probe()`, `hexium_init_done()`, `vidioc_*input`, `hexium_attach()/detach()`, and the PCI extension table; it depends on `saa7146_vv`, raw SMBus access, and subsystem-ID or decoder-presence detection. Risks/study notes: `std_callback()` is a stub, old-board identification is heuristic, several register comments indicate uncertainty, and errors are often returned as `-1` rather than richer kernel errno values.
