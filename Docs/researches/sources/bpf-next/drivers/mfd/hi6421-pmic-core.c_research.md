# Research: sources/bpf-next/drivers/mfd/hi6421-pmic-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/hi6421-pmic-core.c`
- Purpose: MMIO MFD core for HiSilicon HI6421-family PMICs.
- Important symbols/config: one shared regmap config with 32-bit bus addresses / 8-bit values; OF match data selects `HI6421` vs `HI6421_V530`; child tables differ only in regulator driver name.
- Dependencies/integration: initializes regmap with `devm_regmap_init_mmio_clk()`, conditionally programs HI6421 over-current debounce bits, then registers regulator child devices with `devm_mfd_add_devices()`.
- Risks: the HI6421 debounce `regmap_update_bits()` result is ignored before continuing; there is no interrupt or fault handling in this core, so child drivers rely only on raw register access.
- Study notes: this file is narrowly scoped to picking the correct regulator subdriver and a small amount of PMIC-specific setup.
