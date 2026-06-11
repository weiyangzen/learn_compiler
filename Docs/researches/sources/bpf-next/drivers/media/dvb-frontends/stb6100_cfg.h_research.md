# Research: sources/bpf-next/drivers/media/dvb-frontends/stb6100_cfg.h

Source group: `group-002122-7529cc02ff08`
Grouped report: `Docs/researches/groups/group-002122-7529cc02ff08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb6100_cfg.h`
- Purpose: Thin helper wrappers around tuner `get_frequency`, `set_params`, and `get_bandwidth`/`set_bandwidth`.
- Important symbols: `stb6100_get_frequency`, `stb6100_set_frequency`, `stb6100_get_bandwidth`, `stb6100_set_bandwidth`.
- Dependencies: `dvb_frontend_ops`, `dvb_tuner_ops`, and `dtv_property_cache`.
- Integration role: Lets other code adjust only one logical tuner property at a time by temporarily zeroing the other field in `dtv_property_cache` before calling `tuner_ops->set_params()`.
- Risks: No I2C gate handling; wrappers trust `set_params()` side effects and restore cached fields only after the call; errors are logged generically as “Invalid parameter”.
- Study notes: These helpers are policy shims, not hardware code. They assume the tuner implements a combined `set_params()` rather than dedicated frequency/bandwidth callbacks.
