# Research: sources/bpf-next/drivers/opp/ti-opp-supply.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/opp/ti-opp-supply.c`
- Purpose: Texas Instruments OPP supply helper that overrides generic regulator sequencing to account for optimized efuse voltages and a two-regulator VDD/VBB transition model.
- Important symbols/config: `struct ti_opp_supply_data` caches efuse-derived voltage mappings and scratch supply arrays; `_store_optimized_voltages()` parses `ti,efuse-settings` and `ti,absolute-max-voltage-uv`; `ti_opp_config_regulators()` performs ordered VDD/VBB scaling around OPP transitions; OF match data controls efuse mask/units and special flags.
- Dependencies: platform driver + OF match table, regulator consumer API, `dev_pm_opp_set_config_regulators()`, CPU device lookup, MMIO efuse reads.
- Integration role: the probe installs a platform-specific `config_regulators` callback into the OPP core for CPU0, letting normal OPP transitions call into TI-specific voltage programming logic.
- Risks: file-global `opp_data` means singleton state, so this implementation is not naturally multi-instance; probe hardcodes `get_cpu_device(0)`; restore path assumes old OPP supply info remains readable; `WARN_ON(count != 2)` documents but does not prevent wrong topology.
- Study notes: the interesting logic is not table parsing but transition ordering. Read `_opp_set_voltage()` and `ti_opp_config_regulators()` together.
