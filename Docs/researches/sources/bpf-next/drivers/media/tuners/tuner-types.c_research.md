# Research: sources/bpf-next/drivers/media/tuners/tuner-types.c

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/tuner-types.c`
- Purpose: static database mapping tuner type IDs to tuning ranges, control bytes, IF offsets, init/sleep sequences, and capability flags used by `tuner-simple.c`.
- Important symbols: many `struct tuner_range` and `struct tuner_params` arrays; global exported `const struct tunertype tuners[]`; exported `tuner_count`; helper init byte arrays like `tua603x_agc103/112`.
- Dependencies: `media/tuner.h`, `media/tuner-types.h`, kernel module export machinery.
- Integration role: this is the policy/config data source behind `simple_tuner_attach()` and `simple_dvb_configure()`; also documents which tuner IDs are delegated to other dedicated drivers (`TUNER_TEA5767`, `TUNER_TEA5761`, `TUNER_XC4000`, `TUNER_XC5000`, etc.).
- Risks: heavy reliance on magic numbers and duplicated tables; comments admit incomplete normalization and historical FIXME items; incorrect `tunertype` selection upstream will silently misprogram hardware.
- Study notes: treat it as data, not algorithm. For any specific tuner, read its `tuners[]` entry, then the referenced `tuner_params`, then the matching ranges and flags.
