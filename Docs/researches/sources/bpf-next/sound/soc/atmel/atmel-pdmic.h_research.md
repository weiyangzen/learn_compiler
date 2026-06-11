# Research: sources/bpf-next/sound/soc/atmel/atmel-pdmic.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-pdmic.h`
Purpose: register/bit definitions for the PDMIC block, including enable, clock source/prescaler, capture-data register, overrun interrupt, and DSP gain/offset/filter fields. It is the companion header for `atmel-pdmic.c`; the main study value is field meaning, especially `DSPR0/DSPR1` gain and offset encoding. Risk is again manual macro maintenance.
