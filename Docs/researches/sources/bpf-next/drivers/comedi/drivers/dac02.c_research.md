# Research: sources/bpf-next/drivers/comedi/drivers/dac02.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/dac02.c`
- Purpose: legacy manual-attach driver for DAC-02-compatible 2-channel AO boards.
- Important symbols/configuration: attach option is just I/O base. `das02_ao_ranges` documents jumper-selected ranges; register map is `DAC02_AO_LSB/MSB`. AO is 12-bit with double-buffered write semantics.
- Dependencies: Comedi core and port I/O.
- Integration role: one AO subdevice only. `dac02_ao_insn_write()` performs range-dependent value encoding, including complementary offset-binary inversion for bipolar outputs, then writes LSB and MSB in latch order.
- Risks: actual output range is connector-jumper selected, not software-detectable. No reads from hardware, no command support, and no validation beyond Comedi range metadata.
- Study notes: the main subtlety is the bipolar encoding transformation before splitting the 12-bit sample into nibble/byte writes.
