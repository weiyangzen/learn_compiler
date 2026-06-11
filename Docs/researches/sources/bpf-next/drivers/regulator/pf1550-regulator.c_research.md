# Research: sources/bpf-next/drivers/regulator/pf1550-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pf1550-regulator.c`
- Purpose: PF1550 regulator subdriver for an MFD-style parent, registering 7 regulators and wiring parent-provided platform IRQs into regulator notifications.
- Important symbols: `struct pf1550_desc` adds standby voltage/enable metadata; `PF_SW/PF_LDO/PF_VREF` macros generate descriptors; `pf1550_set_ramp_delay()` programs a bit in `vsel_reg + 4`.
- Dependencies/integration: depends on `linux/mfd/pf1550.h` for register/IRQ IDs and on parent `pf1550_ddata` for `regmap`, `dvs1_enable`, and `dvs2_enable`; probe runs as platform device `pf1550-regulator`.
- Configuration behavior: `SW1`/`SW2` dynamically switch from linear DVS ops to table-based ops if OTP says DVS is disabled; suspend enable/disable and suspend voltage programming are implemented for bucks and LDOs.
- Risks: IRQ dispatch looks suspicious: SW1/SW2/SW3 current-limit cases notify only the regulator named `"SW3"`, and LDO fault cases notify only `"LDO3"`, regardless of which IRQ fired. That is likely a bug or incomplete implementation.
- Study notes: the file shows a pattern where per-device descriptor copies are mutated at probe time to reflect OTP capability.
