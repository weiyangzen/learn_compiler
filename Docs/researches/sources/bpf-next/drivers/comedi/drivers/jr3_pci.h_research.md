# Research: sources/bpf-next/drivers/comedi/drivers/jr3_pci.h

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/jr3_pci.h`
Header defining the JR3 DSP memory ABI: helper accessors for 16-bit values stored on 32-bit boundaries and a large set of structs/enums mirroring the sensor’s mapped memory (`jr3_sensor`, `jr3_block`, error bits, transforms, thresholds). Its integration role is foundational for `jr3_pci.c`, which relies on exact offsets and semantic comments to load firmware, poll status, and expose force/torque channels. Study notes: this file is effectively the hardware contract; correctness depends on structure layout matching the board’s DSP RAM layout, and many enums/comments document sensor semantics that the driver only partially uses.
