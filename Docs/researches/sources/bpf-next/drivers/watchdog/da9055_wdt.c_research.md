# Research: sources/bpf-next/drivers/watchdog/da9055_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/da9055_wdt.c`
- Purpose: Dialog DA9055 PMIC watchdog driver with discrete timeout selector programming and simple ping/start/stop operations.
- Key symbols/config: `da9055_wdt_maps[]` includes `0` for disable and sparse second values, `DA9055_TWDMIN` enforced by unconditional `mdelay(256)` before ping, module param `nowayout`.
- Dependencies/integration: parent `struct da9055` MFD with `da9055_reg_update`; probe immediately stops the watchdog before registering the watchdog device.
- Risks/study notes: no dynamic timeout init from module param/DT beyond default `4s`; ping always blocks for 256 ms; stop is implemented by programming timeout selector `0`, so set_timeout semantics are tightly coupled to start/stop state.
