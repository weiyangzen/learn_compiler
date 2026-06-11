# Research: sources/bpf-next/drivers/comedi/drivers/jr3_pci.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/jr3_pci.c`
PCI Comedi driver for JR3 force sensor boards; it maps one sensor block per subdevice, loads DSP firmware from `comedi/jr3pci.idm`, and then uses a timer-driven polling state machine to wait for a sensor, apply identity transforms, set full scales, and establish offsets. Important symbols are the board table by sensor count, firmware parser/writer (`read_idm_word()`, `jr3_write_firmware()`), per-subdevice dynamic ranges/maxdata lists, and poll states `state_jr3_*`. Risks/study notes: reads return `-EAGAIN` until async initialization settles, behavior depends on opaque DSP memory layout from `jr3_pci.h`, firmware parsing is permissive text scanning rather than strict validation, and initialization timing is heuristic.
