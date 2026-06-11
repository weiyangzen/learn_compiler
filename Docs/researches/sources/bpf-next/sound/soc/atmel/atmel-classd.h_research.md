# Research: sources/bpf-next/sound/soc/atmel/atmel-classd.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-classd.h`
Purpose: register and bitfield definitions for the Class D block. It is a straight companion header for `atmel-classd.c`; study it as the meaning of `CLASSD_MR`, `CLASSD_INTPMR`, mute/gain/EQ fields, and DMA target register `CLASSD_THR`. Main risk is purely maintenance: all encoding is manual macro math.
