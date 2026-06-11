# Research: sources/bpf-next/drivers/pwm/pwm-atmel-hlcdc.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-atmel-hlcdc.c`
- Purpose: PWM backend for the Atmel/Microchip HLCDC backlight PWM block.
- Important symbols: `atmel_hlcdc_pwm_apply()` selects slow/system clock, computes prescaler and 8-bit duty field `PWMCVAL`, applies chip-specific errata flags, and toggles `ATMEL_HLCDC_PWM`; suspend/resume replay state and manage `periph_clk`.
- Dependencies/integration: parent `struct atmel_hlcdc`, regmap/clock framework, OF match data carrying errata, and classic `pwmchip_add()`/`remove()`.
- Risks: only one channel and `.apply` only; duty cannot represent full 100% because hardware tops out at `255/256`; errata materially alter valid clock choices/dividers.
- Study notes: clock-source selection and errata are the core logic; unlike many simpler drivers, period feasibility depends on both clock family and silicon revision.
