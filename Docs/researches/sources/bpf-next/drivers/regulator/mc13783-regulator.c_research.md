# Research: sources/bpf-next/drivers/regulator/mc13783-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mc13783-regulator.c`
- Purpose: Freescale MC13783 regulator driver built on the shared MC13xxx core, covering switchers, configurable linear regulators, fixed regulators, GPIO-like outputs, and SPI-controlled power gates.
- Important symbols/config: the large `MC13783_REG_*` bitfield block defines the ABI between regulator IDs and PMIC register layout; voltage selector tables (`mc13783_sw1x_val`, `mc13783_vgen_val`, etc.) encode exact selector semantics; `mc13783_powermisc_rmw()` preserves inverted PWGT state.
- Dependencies/integration: relies on `mc13xxx.h` macros to build `mc13783_regulators[]`, and on the generic `mc13xxx_regulator_ops` / `mc13xxx_fixed_regulator_ops`; probe consumes either DT-parsed or platform regulator init data and registers only requested regulators.
- Risks/study notes: the custom GPO ops are not simple enable bits because PWGT enable polarity is inverted and shadowed in `powermisc_pwgt_state`; the `MC13783_GPO_DEFINE` entries for GPO2/3/4 all use node name `gpo1`, which looks like a DT matching bug, and probe error reporting uses `mc13783_regulators[i]` instead of the selected `id`.
