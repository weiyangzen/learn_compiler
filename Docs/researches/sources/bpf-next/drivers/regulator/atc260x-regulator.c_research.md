# Research: sources/bpf-next/drivers/regulator/atc260x-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/atc260x-regulator.c`
- Regulator driver for Actions Semi ATC2603C and ATC2609A PMICs. It supports multiple descriptor styles: fixed, linear, linear-range, pickable-range, bypass-capable, and switch/bypass/discharge outputs.
- Important symbols are `struct atc260x_regulator_data` for fixed voltage-transition delays, the many descriptor-construction macros for each PMIC family, and the family-specific descriptor arrays `atc2603c_reg[]` / `atc2609a_reg[]`.
- Dependencies: ATC260x MFD core for `ic_type`, `ic_ver`, and `regmap`; regulator core helpers for regular, bypass, pickable-linear-range, and active-discharge operations; DT matching happens through `of_match` fields in descriptors.
- Integration role: probe selects the descriptor array based on PMIC type/version, adjusts per-family voltage timing constants, and registers every regulator. ATC2603C version B replaces only DCDC2 with a different descriptor at runtime.
- Risks/quirks: a few rails are undocumented or fixed/no-op (`LDO8`, `LDO12`) but intentionally exposed; enable semantics vary by rail, including inverted enable for `SWITCHLDO1`; voltage ramp timing is modeled as a constant per family, not per rail/register setting.
- Study notes: this file is almost entirely declarative; the most useful reading path is “ops families” first, then the macro-expanded tables for each PMIC.
