# Research: sources/bpf-next/drivers/regulator/mt6363-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6363-regulator.c`
- Purpose: full-featured MediaTek MT6363 PMIC regulator driver over SPMI, with bucks, linear LDOs, pickable-range LDOs, load-based operating mode switching, and optional over-current protection IRQ enablement.
- Important symbols: `struct mt6363_regulator_info` adds LP/FCCM registers, load-threshold state, saved operating-mode programming, delayed OC re-enable work, and mapped IRQ numbers; macro families `MT6363_BUCK`, `MT6363_LDO_L*`, `MT6363_LDO_VT` populate `mt6363_regulators[]`.
- Custom behavior: enable/disable for many bucks uses set/clear shadow registers (`EN_SET_OFFSET`, `EN_CLR_OFFSET`); `mt6363_regulator_set_mode()` handles FCCM unlock, LP exit delays, and unsupported FAST mode for some rails; `mt6363_regulator_set_load()` rewrites op-mode registers based on `lp_imax_uA`; `mt6363_vemc_set/get_voltage_sel()` and `mt6363_va15_set_voltage_sel()` implement trap/unlock/auxiliary-write special cases.
- Dependencies/integration: probe creates a child SPMI regmap with `devm_regmap_init_spmi_ext()`, wakes the PMIC with an initial read, resolves PMIC-internal hardware IRQs through the parent IRQ domain, then registers each regulator and backs up original op-mode settings when load-based switching is supported.
- Risks: the VEMC selector logic is subtle and worth auditing closely; it mixes linear-range indexing, trap-dependent selector fields, and manual unlock/relock. The file mutates global `mt6363_regulators[]` state at probe time by storing `virq`, delayed work, and backup registers, so concurrent multi-device use would rely on “one PMIC instance” assumptions.
- Study notes: this is one of the richer regulator drivers in the set. The key areas are SPMI regmap creation, operation-mode backup/restore, and the OC IRQ flow (`mt6363_set_ocp()` -> `mt6363_oc_isr()` -> delayed re-enable).
