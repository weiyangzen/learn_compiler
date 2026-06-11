# Research: sources/bpf-next/drivers/regulator/palmas-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/palmas-regulator.c`
- Purpose: large TI Palmas/TPS65917 PMIC regulator driver covering SMPS rails, LDOs, and external resource enables, with extensive DT-to-platform-data translation and hardware sleep/external-request configuration.
- Important symbols: `palmas_generic_regs_info[]` and `tps65917_regs_info[]` define per-rail register locations; `palmas_*_registration()` and `tps65917_*_registration()` build descriptors at runtime; `palmas_dt_to_pdata()` uses `of_regulator_match()` plus TI-specific properties such as `ti,warm-reset`, `ti,roof-floor`, `ti,mode-sleep`, and `ti,enable-ldo8-tracking`.
- Custom behavior: SMPS mode is tracked in software (`pmic->current_reg_mode`) so enable values can preserve the chosen active mode; ramp delay comes from hardware TSTEP fields; LDO8 tracking mode rewrites voltage interpretation; external request/sleep control is configured through requestor tables and `palmas_ext_control_req_config()`.
- Dependencies/integration: deeply tied to the Palmas MFD core, multiple register bases, and per-chip driver-data tables. The probe path identifies SMPS slaving (`smps123`, `smps457`), builds runtime descriptors in `pmic->desc[]`, and registers only the rails available for the detected configuration.
- Risks: probe mutates global driver-data structures for some compatibles, notably the TPS659038 `REGEN2` address and `has_regen3`, so multi-instance or mixed-compatible scenarios would be fragile; much behavior depends on platform/DT init structs being correct before registration.
- Study notes: this is a runtime-descriptor-construction driver rather than a static table driver. Focus on the split between DT parsing, per-family driver-data, and the separate SMPS/LDO/ext-reg init flows.
