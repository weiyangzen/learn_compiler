# Research: sources/bpf-next/drivers/media/tuners/tuner-simple.h

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/tuner-simple.h`
- Purpose: public attach interface for the generic simple tuner driver.
- Important symbols: `simple_tuner_attach()` declaration and disabled-driver inline stub.
- Dependencies: I2C, DVB frontend, `CONFIG_MEDIA_TUNER_SIMPLE`.
- Integration role: bridge drivers use this attach point when a board maps to one of the IDs in `tuners[]`.
- Risks: callers need the correct `type` index from `media/tuner-types.h`; disabled builds fail at runtime with `NULL`.
- Study notes: the real configuration surface is the tuner type ID, not this header itself.
