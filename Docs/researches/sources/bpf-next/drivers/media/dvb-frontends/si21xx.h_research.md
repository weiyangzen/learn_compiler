# Research: sources/bpf-next/drivers/media/dvb-frontends/si21xx.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/si21xx.h`
- Purpose: public attach/config header for the SI21xx demod driver.
- Important symbols/config: `struct si21xx_config` only carries demod I2C address and `min_delay_ms`; `si21xx_attach()` is Kconfig-gated; `si21xx_writeregister()` is a thin helper that dispatches through `fe->ops.write`.
- Dependencies/integration: includes both legacy `<linux/dvb/frontend.h>` and media frontend API; callers must provide a ready `i2c_adapter`.
- Risks: `min_delay_ms` is defined but not used in visible implementation; helper depends on `fe->ops.write` semantics being exactly 2-byte register writes.
