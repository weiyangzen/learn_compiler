# Research: sources/bpf-next/drivers/regulator/max77693-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77693-regulator.c`
- Purpose: shared regulator driver for MAX77693 and MAX77843 charger/safeout blocks, mostly safeout voltage outputs plus a charger-current regulator abstraction.
- Important symbols/config: `struct chg_reg_data` captures per-chip current register layout; `max77693_chg_get/set_current_limit()` treat first several selector values as a single 60mA step; `max77693_get_regmap()` routes MAX77843 charger accesses to `regmap_chg` while safeouts stay on the main regmap.
- Dependencies/integration: platform driver keyed by device ID `TYPE_MAX77693` vs `TYPE_MAX77843`, using parent MFD-provided regmaps and different descriptor arrays.
- Risks/study notes: comment explicitly notes MAX77693 path actually manipulates maximum input current rather than fast-charge current, so the regulator abstraction is semantically imperfect; driver passes charger `chg_reg_data` as shared `driver_data` for all registered regulators, which is fine only because safeout ops ignore it.
