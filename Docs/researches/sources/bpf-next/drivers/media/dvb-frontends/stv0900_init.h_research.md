# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0900_init.h

Source group: `group-002123-ad9d8bf2db4f`
Grouped report: `Docs/researches/groups/group-002123-ad9d8bf2db4f_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0900_init.h`
- Purpose: static data header containing calibration/lookup tables and power-on register scripts used by the core driver.
- Important symbols/configuration: `stv0900_s2_cn` maps demod noise metric to DVB-S2 C/N; `stv0900_rf` maps AGC readings to approximate RF power; the `FE_STV0900_*CarLoop*` arrays encode carrier-loop tuning values by modulation/modcod, pilot state, symbol-rate bucket, and chip cut; `STV0900_InitVal` and `STV0900_Cut20_AddOnVal` are the hardware init scripts.
- Dependencies: uses enums and table structs from `stv0900_priv.h` and register constants from `stv0900_reg.h` via the including C file.
- Integration role: `stv0900_core.c` uses these tables for SNR interpolation, signal strength interpolation, carrier-loop optimization, and bulk register programming during startup.
- Risks: this file is almost entirely magic numbers, so correctness depends on array ordering, exact sizes, and comment discipline. Because the data is declared `static const` in a header, every translation unit that includes it gets its own copy; that is fine for a single-user include pattern, but wasteful if included broadly.
- Study notes: split the content into three categories while reading: metric interpolation tables, carrier-loop optimization tables, and init scripts. The comments are valuable because the values themselves are opaque.
