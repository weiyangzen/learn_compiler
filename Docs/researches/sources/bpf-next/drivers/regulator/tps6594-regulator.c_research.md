# Research: sources/bpf-next/drivers/regulator/tps6594-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/tps6594-regulator.c`
- Purpose: regulator driver for TI TPS6594/TPS6593, TPS65224/TPS652G1, and LP8764 PMIC variants; it describes BUCK/LDO regulators, multi-phase combinations, and regulator/error IRQ wiring.
- Key symbols/config: `TPS6594_REGULATOR()` builds `regulator_desc` entries; per-chip `tps6594_regulator_desc` selects descriptor tables, IRQ tables, and external monitor IRQ coverage; voltage behavior is encoded in `linear_range` arrays and `regulator_ops` sets for BUCKs/LDOs.
- Integration, risks, study notes: probe depends on parent `struct tps6594`, regmap, DT node names matching `buck12`/`buck34`/etc, and named platform IRQs; visible bug risk: external IRQs allocate `struct tps6594_ext_regulator_irq_data` but register `tps6594_regulator_irq_handler()`, which expects `struct tps6594_regulator_irq_data` and dereferences `rdev`; multi-phase DT scanning also dereferences `np`/parents without NULL checks.
