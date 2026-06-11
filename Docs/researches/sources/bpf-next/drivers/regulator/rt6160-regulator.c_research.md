# Research: sources/bpf-next/drivers/regulator/rt6160-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt6160-regulator.c`
- Purpose: I2C buck-boost regulator driver for RT6160/RT6166 with optional hardware enable GPIO and regcache-based power-off persistence.
- Important symbols/configuration: `struct rt6160_priv` stores a dynamic descriptor plus enable GPIO state; `probe()` detects RT6160 vs RT6166 by vendor nibble and adjusts minimum voltage. `richtek,vsel-active-low` chooses which VSEL register is live; suspend voltage targets the inactive bank.
- Dependencies/integration: regmap with flat cache, optional `"enable"` GPIO, and generic regulator helpers for voltage/ramp plus custom enable/disable that toggle regcache cache-only mode.
- Risks: `disable()` returns `-EINVAL` if no enable GPIO exists, so pure-I2C disable is unsupported. Error flags interpret `PGSTAT_MASK` as a failure condition when set, which is worth checking against silicon semantics because the naming suggests “power good.”
- Study notes: the cache-sync-on-enable design implies register writes while disabled are preserved in software and replayed on re-enable.
