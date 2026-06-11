# Research: sources/bpf-next/drivers/media/dvb-frontends/zl10353_priv.h

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/zl10353_priv.h`
- Purpose: private register/ID definitions shared by `zl10353.c`.
- Important symbols: chip IDs `ID_ZL10353`, `ID_CE6230`, `ID_CE6231`; `msb/lsb` macros; `enum zl10353_reg_addr` naming many demod registers.
- Dependencies: none besides normal C preprocessing.
- Integration role: gives symbolic names to otherwise opaque register numbers.
- Risks: register enum is partial, not a full datasheet model; raw helper macros assume integer-like arguments.
- Study notes: useful map when reading the demod programming flow in the implementation.
