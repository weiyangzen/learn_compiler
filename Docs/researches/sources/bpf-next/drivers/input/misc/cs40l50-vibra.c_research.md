# Research: sources/bpf-next/drivers/input/misc/cs40l50-vibra.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/cs40l50-vibra.c`
- Purpose: advanced haptics driver for CS40L50 using DSP-managed waveform banks, open wavetable uploads, and force-feedback custom effects.
- Important symbols: waveform bank ranges, `struct cs40l50_vibra_dsp`, `struct cs40l50_effect`, ordered workqueue-backed upload/play/erase workers, and FF hooks `upload`/`playback`/`erase`.
- Dependencies: CS40L50 MFD/regmap helpers, runtime PM, Linux FF input API.
- Integration role: exposes one `FF_PERIODIC + FF_CUSTOM` effect slot, interprets custom data as bank/index or OWT payload, optionally maps effects to DSP GPIO triggers, and serializes DSP memory operations through a dedicated workqueue.
- Risks: custom-data validation is thin: code reads `custom_data[0]` and sometimes `[1]` without first proving `custom_len` is large enough; OWT uploads depend on DSP free-space registers and list-maintained index bookkeeping.
- Study notes: RAM/ROM effects are referenced by index, while OWT effects are uploaded into DSP memory and reindexed on erase; playback loops sleep for the effect replay length inside workqueue context.
