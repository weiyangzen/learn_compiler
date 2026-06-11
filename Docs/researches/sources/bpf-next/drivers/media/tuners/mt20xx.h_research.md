# Research: sources/bpf-next/drivers/media/tuners/mt20xx.h

Source group: `group-002239-a77921359a54`
Grouped report: `Docs/researches/groups/group-002239-a77921359a54_research.md`

## `sources/bpf-next/drivers/media/tuners/mt20xx.h`
- Purpose: public declaration for the legacy `microtune_attach()` helper.
- Important symbols/config: exports attach with `(frontend, i2c_adapter, i2c_addr)` and a Kconfig-dependent warning stub.
- Dependencies/integration: includes `linux/i2c.h` and `media/dvb_frontend.h`; no dedicated config struct is used.
- Risks: API surface is very small, so all chip selection and policy remain implicit in runtime probe logic from `mt20xx.c`.
- Study notes: callers only supply bus/address; driver figures out whether it is `MT2032` or `MT2050`.
