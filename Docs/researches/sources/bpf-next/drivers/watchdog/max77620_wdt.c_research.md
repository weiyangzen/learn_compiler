# Research: sources/bpf-next/drivers/watchdog/max77620_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/max77620_wdt.c`
- Purpose/integration: PMIC-backed watchdog driver for MAX77620 and MAX77714 variants, using parent `regmap` and variant data to normalize register layout differences.
- Key symbols/dependencies: Variant struct supplies `ONOFF/CNFG_GLBL2/CNFG_GLBL3` offsets, `WDTC` ping mask, and enable bits; timeout selection is quantized to 2/16/64/128 seconds by writing `MAX77620_TWD_MASK`.
- Risks/study notes: Changing timeout requires a watchdog clear first, and the code follows that hardware rule explicitly; probe sets restart-on-expiry (`WD_RST_WK`) and auto-clear-in-sleep/off policy bits before registration; running-state detection is read from config register and only reflects PMIC state visible here.
