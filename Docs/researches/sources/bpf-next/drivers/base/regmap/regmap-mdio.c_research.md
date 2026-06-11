# Research: sources/bpf-next/drivers/base/regmap/regmap-mdio.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-mdio.c`
- Purpose/integration: adds MDIO regmap support for Clause 22 and Clause 45 by mapping regmap operations onto `mdiodev_*` helpers. `__regmap_init_mdio()` / `__devm_regmap_init_mdio()` select `regmap_mdio_c22_bus` for `reg_bits == 5` or `regmap_mdio_c45_bus` for `reg_bits == 21`, both with `val_bits == 16`.
- Risks/study notes: register numbers are range-checked against `REGNUM_C22_MASK` / `REGNUM_C45_MASK`, and Clause 45 splits `reg` into device address and register number using `REGMAP_MDIO_C45_*` macros. This backend is intentionally narrow: unsupported bit widths return `-EOPNOTSUPP` rather than attempting any generic framing.
