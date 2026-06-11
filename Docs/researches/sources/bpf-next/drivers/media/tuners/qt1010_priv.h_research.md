# Research: sources/bpf-next/drivers/media/tuners/qt1010_priv.h

Source group: `group-002240-9f17ecd9e2ff`
Grouped report: `Docs/researches/groups/group-002240-9f17ecd9e2ff_research.md`

## `sources/bpf-next/drivers/media/tuners/qt1010_priv.h`
- Purpose: private constants and state definition for QT1010.
- Important symbols: register comment block documents inferred meanings; frequency constants `QT1010_STEP`, `QT1010_MIN_FREQ`, `QT1010_MAX_FREQ`, and `QT1010_OFFSET`; op codes `QT1010_WR`, `QT1010_RD`, `QT1010_M1`; `qt1010_i2c_oper_t`; `struct qt1010_priv` with cached init-derived register values and current frequency.
- Dependencies/integration: shared only by `qt1010.c`; the init/tune scripts use these constants extensively.
- Risks: much of the register map is explicitly uncertain, so any future modification needs empirical validation.
- Study notes: this file is the decoder ring for the otherwise cryptic script arrays in `qt1010.c`.
