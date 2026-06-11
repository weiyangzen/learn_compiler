# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2841er_priv.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er_priv.h`
Minimal private header for CXD2841ER-family internals. It defines bus target selectors (`I2C_SLVX`, `I2C_SLVT`), several chip IDs, a DVB-S polling interval constant, a CNR lookup/value pair struct, and a small DVB-T2 profile enum. Dependencies are only implicit consumers in the unseen implementation. Study note: this file is mostly register/protocol metadata, so chip-family branching likely keys off these IDs elsewhere; no behavior is implemented here.
