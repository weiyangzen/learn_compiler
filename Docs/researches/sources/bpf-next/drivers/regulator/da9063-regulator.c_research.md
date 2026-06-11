# Research: sources/bpf-next/drivers/regulator/da9063-regulator.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9063-regulator.c`
- Purpose: richer DA9063/DA9063L platform regulator driver covering BUCKs, merged-BUCK modes, LDOs, suspend controls, overcurrent notifiers, and voltage monitor enable bits.
- Important symbols: `BFIELD()` compresses mask-to-`REG_FIELD` setup; `da9063_regulator_info` adds `vmon`; descriptor-building macros `DA9063_LDO`, `DA9063_BUCK`, and `DA9063_BUCK_COMMON_FIELDS` generate the large static table; `regulators_models[]` trims the table for DA9063L.
- Configuration: model selection depends on `da9063->type`; runtime BUCK merge state comes from `DA9063_REG_CONFIG_H` and removes incompatible entries (`BCORE1/2` vs `BCORES_MERGED`, `BMEM/BIO` vs merged form). DT parsing uses `da9063_matches[]` and stores init data/of_nodes by regulator ID.
- Dependencies: parent DA9063 MFD core and registers, regulator DT parsing (`of_regulator_match`), regmap fields, and regulator core suspend/current-limit helpers.
- Integration role: `da9063_regulator_probe()` parses DT, chooses model table, checks merge bits, allocates only usable regulators, validates XVP constraints from `init_data`, registers each regulator, and binds `"LDO_LIM"` IRQ to `da9063_ldo_lim_event()`.
- Risks/study notes: overdrive support is special-cased only for BCORE/BPRO-style BUCKs via `DA9063_REG_CONFIG_H`; current limit programming doubles/halves effective limits when overdrive toggles; XVP support is limited to enable/disable via `vmon` and explicitly requires UV/OV limits/severity to match.
