# Research: sources/bpf-next/include/linux/comedi/comedi_8255.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_8255.h`
- Purpose: generic COMEDI support for 8255 digital I/O subdevices.
- Important symbols/configuration: register offsets/control bits and init helpers for I/O-port, MMIO, or callback-backed access; `subdev_8255_regbase()` exposes configured base.
- Dependencies: COMEDI core and optional `CONFIG_HAS_IOPORT`.
- Integration role: low-level drivers can instantiate a standard 8255-backed COMEDI subdevice without rewriting common DIO control logic.
- Risks: port direction/mode encoding lives in control-word bits and must match hardware wiring; `CONFIG_HAS_IOPORT` absence turns port-IO init into `-ENXIO`.
- Study notes: smaller and simpler than the 8254 helper; mostly a subdevice-construction convenience layer.
