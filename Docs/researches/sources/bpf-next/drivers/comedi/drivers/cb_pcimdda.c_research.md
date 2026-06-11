# Research: sources/bpf-next/drivers/comedi/drivers/cb_pcimdda.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/cb_pcimdda.c`
- Purpose: dedicated driver for the PCIM-DDA06-16 AO board with 6 AO channels and one 8255 DIO block.
- Important symbols/configuration: only two register concepts matter here: per-channel AO registers `PCIMDDA_DA_CHAN(x)` and the 8255 base. The driver assumes the hardware jumper is at the factory default bipolar 5 V output range.
- Dependencies: Comedi PCI core and `comedi_8255`.
- Integration role: `auto_attach()` maps BAR3, creates an AO subdevice with readback and a DIO subdevice via `subdev_8255_io_init()`. `cb_pcimdda_ao_insn_read()` is unusual: it performs an I/O read to trigger simultaneous transfer mode, then returns cached readback data.
- Risks: range and update mode are hardware-jumper controlled and invisible to software, so the exported range table may be wrong for a given board setup. No command support. Simultaneous transfer behavior is only indirectly exposed through AO read, which is easy to miss at the API level.
- Study notes: this file is intentionally narrow. The key design detail is the read-triggered simultaneous AO transfer mode described in the header and implemented in `cb_pcimdda_ao_insn_read()`.
