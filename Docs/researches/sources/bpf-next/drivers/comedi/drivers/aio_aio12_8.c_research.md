# Research: sources/bpf-next/drivers/comedi/drivers/aio_aio12_8.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/aio_aio12_8.c`
- Legacy ISA driver for three related ACCES PC/104 boards (AIO12-8, AI12-8, AO12-4). Important symbols are the register map for ADC/DAC/8254/8255, board capability table `board_types`, synchronous AI using `AIO12_8_ADC_MODE_NORMAL | ... | RANGE | CHAN`, bipolar `comedi_offset_munge()`, and AO writes gated by `AIO12_8_DAC_ENABLE_REF_ENA`.
- Integration creates up to four subdevices: AI, AO, 8255 DIO, and 8254 counter; only synchronous operations are implemented. Risks: many interrupt-related registers are defined but unused, AI always uses internal timing with polling, and the counter subdevice only supports clock-source query for channel 1’s fixed 1 MHz source.
