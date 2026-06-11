# Research: sources/bpf-next/drivers/gpio/gpio-i8255.h

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-i8255.h`
- Purpose: public interface for the i8255 regmap-backed GPIO helper.
- Important symbols/configuration: `struct i8255_regmap_config` requires `parent`, `map`, and `num_ppi`; optional `names` and `domain`; macro `i8255_volatile_regmap_range(_base)` marks only data ports volatile.
- Dependencies/integration: consumed by concrete drivers wrapping an 8255 through regmap; paired with exported `devm_i8255_regmap_register()`.
- Risks/study notes: header explicitly documents cache expectations, so callers must shape regmap volatility correctly or direction/data semantics may break.
