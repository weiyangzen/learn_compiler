# Research: sources/bpf-next/drivers/regulator/hi6421-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/hi6421-regulator.c`
Hi6421 PMIC regulator driver defining 22 LDOs plus 6 BUCKs via descriptor-building macros and a static `hi6421_regulator_info[]` table. Important pieces are the per-regulator voltage tables/ranges, mode handling (`mode_mask`, ECO vs sleep), and `hi6421_regulator_enable()` which serializes enables with a mutex because the chip must not power up multiple rails simultaneously. It depends heavily on generic helpers from `helpers.c`, on the parent `hi6421_pmic` regmap, and on platform registration through `devm_regulator_register()`. Risk points: `hi6421_regulator_enable()`, `*_get_mode()`, and `*_set_mode()` ignore `regmap`/helper return values, so registration succeeds even if hardware access later fails; the serialized enable path also always returns `0`, masking underlying errors.
