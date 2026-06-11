# Research: sources/bpf-next/sound/aoa/soundbus/i2sbus/pcm.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/pcm.c`
- Purpose: ALSA PCM implementation for Apple I2S soundbus, including capability discovery, transport programming, DBDMA ring setup, trigger/pointer operations, interrupt-driven period handling, and codec attachment.
- Important symbols/config: `clock_and_divisors()` derives serial-format bits from codec `sysclock_factor`/`bus_factor`; `i2sbus_pcm_open()` intersects codec transfer capabilities and enforces shared-duplex rate/format; `i2sbus_pcm_prepare()` builds the DBDMA ring and programs `serial_format`/`data_word_sizes`; `handle_interrupt()` advances period state and completes graceful stop handling.
- Dependencies/integration: depends on codec contracts from `soundbus.h`, register definitions from `interface.h`, Apple DBDMA register semantics, and ALSA PCM ops; `i2sbus_attach_codec()` lazily creates/registers ALSA PCM streams when codecs join a bus.
- Risks/study notes: the driver assumes one shared transport configuration for both directions, so mixed duplex formats/rates are rejected; multi-codec support is limited because all codecs must share identical `sysclock_factor` and `bus_factor`; graceful stop logic relies on DBDMA status bits and timing-sensitive interrupt completion, so stop/start races are a key area to inspect.
