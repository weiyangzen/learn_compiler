# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci1720.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1720.c`
- Very small PCI auto-attach driver for the Advantech PCI-1720 AO board. Important symbols are the AO LSB/MSB/range/sync registers, the 4-entry AO range table, `pci1720_ao_insn_write()` for per-channel range programming plus 12-bit writes, and BoardID exposure as a 4-bit DI subdevice.
- Integration role is simple: 4-channel AO plus BoardID DI, with synchronized output explicitly disabled at attach. Risks/study notes: synchronized mode exists in hardware but is unsupported here, there is no output-state restore beyond software readback, and conversion timing is handled by a fixed `usleep_range(2, 100)` rather than any completion status.
