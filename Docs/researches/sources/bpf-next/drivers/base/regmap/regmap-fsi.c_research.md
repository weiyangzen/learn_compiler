# Research: sources/bpf-next/drivers/base/regmap/regmap-fsi.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-fsi.c`
- Purpose/integration: provides FSI-backed regmap buses for 8/16/32-bit values, with endian-specific variants selected by `regmap_get_fsi_bus()` from `config->reg_bits`, `config->val_bits`, and `regmap_get_val_endian()`. Entry points `__regmap_init_fsi()` and `__devm_regmap_init_fsi()` pass the chosen `struct regmap_bus` plus `fsi_dev->slave` into core regmap init.
- Risks/study notes: only 8/16/32-bit value widths are supported and 16/32-bit writes reject out-of-range values before truncation. Naming is slightly counterintuitive: `regmap_fsi16le`/`32le` use `cpu_to_be*` and `be*_to_cpu`, so “little” here reflects regmap-endian selection behavior, not raw wire-byte naming.
