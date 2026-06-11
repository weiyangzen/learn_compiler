# Research: sources/bpf-next/drivers/input/misc/max77650-onkey.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/max77650-onkey.c`
- Purpose: ONKEY input driver for MAX77650/77651 PMICs, reporting either a push button (`EV_KEY`) or slide switch (`EV_SW`) based on configuration.
- Important symbols/config: `MAX77650_ONKEY_MODE_*`, simple `struct max77650_onkey`, separate rising/falling IRQ handlers, and optional `linux,code` plus `maxim,onkey-slide` properties.
- Dependencies: Parent PMIC regmap, platform IRQs named `"nEN_F"` and `"nEN_R"`, input core.
- Integration role: `probe()` gets the parent regmap, configures the global ONKEY mode bit, fetches edge IRQs, allocates the input device, requests the two IRQs, and registers input capability. Runtime simply maps falling to release and rising to press.
- Risks: Behavior depends on external IRQ polarity/naming being correct in the parent MFD. There is no suspend/wakeup logic in this leaf driver.
- Study notes: Very thin wrapper over PMIC interrupts. The only real device programming is selecting push vs slide mode.
