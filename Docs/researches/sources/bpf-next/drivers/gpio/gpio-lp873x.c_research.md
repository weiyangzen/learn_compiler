# Research: sources/bpf-next/drivers/gpio/gpio-lp873x.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-lp873x.c`
- Purpose: output-only GPIO driver for two LP873x PMIC GPO lines.
- Important symbols/configuration: 4 bits per GPO in `LP873X_REG_GPO_CTRL`; offset 1 requires switching `CLKIN_PIN_SEL` mux in `LP873X_REG_CONFIG`; `set_config()` toggles open-drain vs push-pull by updating the OD bit within each 4-bit slot.
- Dependencies/integration: platform driver `lp873x-gpio` under LP873x MFD with parent regmap access.
- Risks/study notes: no input support by design; request path is where mux ownership is established, so consumers that never request may see wrong pin function; direction_output and set share the same output-value bit programming pattern.
