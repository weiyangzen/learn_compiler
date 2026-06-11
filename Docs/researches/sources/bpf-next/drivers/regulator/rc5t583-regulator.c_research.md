# Research: sources/bpf-next/drivers/regulator/rc5t583-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/rc5t583-regulator.c`
- Purpose: regulator driver for the Ricoh RC5T583 PMIC, layered on the RC5T583 MFD core and platform data.
- Important symbols: `struct rc5t583_regulator_info` stores descriptor metadata plus deep-sleep/external-control registers; `RC5T583_REG(...)` generates ten regulator definitions (DC0-DC3, LDO0-LDO9) with linear voltage ranges, enable bits, ramp delay, and per-rail enable timing constants.
- Runtime behavior: regulator ops are standard regmap helpers plus `rc5t583_regulator_enable_time()`, which estimates startup delay from the current selector’s voltage and `enable_uv_per_us`.
- Integration/config: probe retrieves `struct rc5t583_platform_data` from the parent MFD device, optionally programs deep-sleep/external power request routing via `rc5t583_ext_power_req_config()`, and registers each regulator with parent regmap and per-rail init data from platform data arrays.
- Dependencies: regulator core, RC5T583 MFD core, regmap-backed helpers, legacy platform-data provisioning.
- Risks: there is no DT path here; the driver depends entirely on platform data arrays being valid and complete. `rc5t583_regulator_enable_time()` does not guard negative returns from selector/voltage lookup, so invalid hardware state could produce nonsensical timing.
- Study notes: this is an older style Linux PMIC driver. Most behavior is macro-generated, so reviewing the `RC5T583_REG(...)` arguments is the fastest way to understand per-rail electrical limits and register placement.
