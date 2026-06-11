# Research: sources/bpf-next/drivers/regulator/rt4801-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt4801-regulator.c`
- Purpose: Richtek RT4801 display-bias regulator driver exposing positive and negative DSV rails with optional per-output enable GPIOs.
- Important symbols/configuration: `struct rt4801_priv` caches enable GPIOs, software enable state, and voltage selectors; descriptor array contains `DSVP` and `DSVN` with linear 4.0V-6.0V range. Custom ops decouple programmed selector storage from actual hardware writes until a rail is enabled.
- Dependencies/integration: I2C regmap plus regulator core; `of_parse_cb` tries to fetch per-regulator `"enable"` GPIO from regulator child nodes, while `probe()` also fetches indexed `"enable"` GPIOs at device level.
- Risks: enable state is software-tracked in `enable_flag`, initialized optimistically to both rails enabled because bootloader may have turned them on; that can diverge from real hardware state. Duplicate GPIO acquisition paths can be confusing, and missing GPIOs degrade to warnings with software-only enable bookkeeping.
- Study notes: voltage changes while disabled only update `priv->volt_sel[]`; actual register programming happens during `enable()`.
