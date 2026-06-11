# Research: sources/bpf-next/drivers/comedi/drivers/aio_iiro_16.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/aio_iiro_16.c`
- ISA driver for a 16-relay/16-isolated-input ACCES board. Important symbols are the split relay/input register map, `aio_iiro_16_read_inputs()`, optional change-of-state IRQ handling in `aio_iiro_16_cos()`, and the async sample format which ORs raw DI state with status bits shifted into the upper halfword.
- Integration provides one DO and one DI subdevice, with the DI upgraded to `SDF_CMD_READ | SDF_LSAMPL` if a supported legacy IRQ is configured. Risks/study notes: IRQ enable/disable is done by port read/write side effects, async streaming is event-only (fixed trigger semantics), and there is no filtering/debounce in visible code.
