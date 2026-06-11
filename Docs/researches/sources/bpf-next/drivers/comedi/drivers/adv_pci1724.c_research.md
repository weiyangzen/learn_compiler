# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci1724.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1724.c`
- PCI-1724U driver centered on 32 AO channels plus two calibration subdevices. The important abstraction is one shared write routine, `adv_pci1724_insn_write()`, with behavior selected by `s->private` holding `PCI1724_DAC_CTRL_MODE_NORMAL`, `_OFFSET`, or `_GAIN`; the DAC control register packs bank/channel/mode/data into a single 32-bit write after polling `PCI1724_SYNC_CTRL_DACSTAT`.
- Integration is PCI auto-attach with three subdevices: user AO, offset calibration, and gain calibration; BoardID is only logged. Risks/study notes: calibration writes can materially change output transfer functions, writes always disable synchronous mode first, and there is no attach-time normalization or readback from actual hardware state beyond Comedi caches.
