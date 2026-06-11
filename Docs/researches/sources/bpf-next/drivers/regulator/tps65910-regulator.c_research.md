# Research: sources/bpf-next/drivers/regulator/tps65910-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65910-regulator.c`
Purpose: Shared TPS65910/TPS65911 regulator driver handling very different rail models: table-based LDOs, coarse/fine DCDC selectors, external sleep-control routing, and shutdown cleanup of external-control assignments. Important symbols are `struct tps65910_reg`, chip-specific `tps_info` arrays, custom voltage get/set/list functions for DCDC and LDO families, `tps65910_set_ext_sleep_config()`, and the DT match arrays parsing `ti,regulator-ext-sleep-control`. Dependencies/integration: platform child of TPS65910/TPS65911 MFD, regmap, OF regulator matching, regulator core, chip-ID branching. Risks/study notes: external sleep control is complex and mutually exclusive across EN1/EN2/EN3/SLEEP; shutdown intentionally clears external-control routing so early boot still sees required rails before bootloader reprograms GPIOs; note the nontrivial DCDC selector normalization and multiplier handling.
