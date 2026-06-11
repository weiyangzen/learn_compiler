# Research: sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.h`
Minimal public header for the LGS-8GL5 driver. It exposes `struct lgs8gl5_config` with only `demod_address` and the Kconfig-guarded `lgs8gl5_attach()` helper.

Integration is straightforward for boards that already manage tuner programming and just need a demod frontend. Study note: the tiny config surface reflects how much policy is baked into the C file’s fixed register programming.
