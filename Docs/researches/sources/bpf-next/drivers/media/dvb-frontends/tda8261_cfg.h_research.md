# Research: sources/bpf-next/drivers/media/dvb-frontends/tda8261_cfg.h

Source group: `group-002127-d5a718fd6be2`
Grouped report: `Docs/researches/groups/group-002127-d5a718fd6be2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/tda8261_cfg.h`
Purpose/integration: helper header with thin wrappers around tuner ops for frequency get/set and a stub bandwidth getter; likely intended for inclusion by a board or demod driver that wants static inline-ish glue without separate compilation. It is not a standalone driver.
Important symbols/configuration: `tda8261_get_frequency()`, `tda8261_set_frequency()`, and `tda8261_get_bandwidth()` returning a fixed `40000000`. Risks/study notes: `tda8261_set_frequency()` ignores its `frequency` argument and simply calls `set_params()` against the property cache, so callers must pre-populate `dtv_property_cache.frequency`.
