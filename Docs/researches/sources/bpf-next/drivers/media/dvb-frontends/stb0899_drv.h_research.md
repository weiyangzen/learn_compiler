# Research: sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_drv.h`
- Purpose: public configuration and attach header for STB0899.
- Important symbols/config: register-table structs `stb0899_s1_reg`/`stb0899_s2_reg`; `enum stb0899_inversion`; `struct stb0899_postproc` for GPIO-driven side effects; large `struct stb0899_config` bundling init tables, clock values, DVB-S2 algorithm constants, TS formatting, and tuner callback hooks.
- Dependencies/integration: board drivers must fully populate this config; `stb0899_attach()` is Kconfig-gated.
- Risks: config is broad and low-level, so callers can misconfigure both hardware init and runtime algorithm constants; several fields are opaque without matching datasheet knowledge.
