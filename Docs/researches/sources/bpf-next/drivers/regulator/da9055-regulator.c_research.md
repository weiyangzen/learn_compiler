# Research: sources/bpf-next/drivers/regulator/da9055-regulator.c

Source group: `group-003123-1d14a97e9015`
Grouped report: `Docs/researches/groups/group-003123-1d14a97e9015_research.md`

## `sources/bpf-next/drivers/regulator/da9055-regulator.c`
- Purpose: regulator driver for Dialog DA9055 PMIC, supporting two bucks and six LDOs with dual register sets for active/suspend voltage ramping and optional GPIO-based set selection.
- Important symbols/configuration: `struct da9055_regulator_info` decomposes each rail into config, voltage, and mode register metadata; `struct da9055_regulator` tracks the live PMIC pointer, descriptor info, registered `rdev`, and whether register set selection is controlled by GPIO (`reg_rselect`). Macros `DA9055_BUCK` and `DA9055_LDO` build the static rail table.
- Dependencies: uses DA9055 MFD reg helpers (`da9055_reg_read`, `da9055_reg_update`), platform data (`struct da9055_pdata`) for regulator init data and GPIO mux choices, optional DT GPIOs named `regulator-enable` and `regulator-select`, regulator regmap helpers, and threaded IRQ registration for over-current notifications on LDO5/LDO6.
- Integration role: probe finds the table entry by `pdev->id`, configures GPIO-based regulator control in `da9055_gpio_init()`, registers the regulator with the core, and optionally installs an IRQ handler that forwards `REGULATOR_EVENT_OVER_CURRENT` into the core notifier chain.
- Behavioral details: voltage reads/writes choose between register set A and B depending on either PMIC selection bits or external GPIO ownership. Suspend helpers program set B as the suspend voltage bank and optionally switch the active bank. Bucks expose current limit and mode control; LDO mode is a simpler sync/sleep bit.
- Risks: suspend and runtime voltage behavior depends on whether A/B set selection is internal or external GPIO-driven; that split is easy to misunderstand. `da9055_gpio_init()` dereferences `pdata` for mux selections once GPIOs are present, so platform data assumptions matter. IRQ setup tolerates `-EBUSY`, meaning over-current notification may be absent without probe failure.
- Study notes: the distinctive concept here is dual voltage register banks. Read `da9055_regulator_get_voltage_sel()`, `set_voltage_sel()`, and `set_suspend_voltage()` together, then inspect `da9055_gpio_init()` to see when bank choice is software-controlled versus delegated to board wiring.
