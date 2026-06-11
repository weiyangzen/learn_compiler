# Research: sources/bpf-next/drivers/input/misc/mc13783-pwrbutton.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/mc13783-pwrbutton.c`
- Purpose: Multi-button power/on-key driver for MC13783, supporting up to three ONOFD inputs with configurable polarity, debounce, reset enable, and per-button keycodes.
- Important symbols/config: `struct mc13783_pwrb`, interrupt sense bits `MC13783_IRQSENSE1_ONOFD*`, PMIC power-control register fields for debounce/reset, and platform data `mc13xxx_buttons_platform_data`.
- Dependencies: MC13xxx core APIs (`mc13xxx_reg_read`, `mc13xxx_irq_request`, locking helpers), platform data, input core, platform driver.
- Integration role: `probe()` reads board-specific platform data, allocates the input device plus private state, configures debounce/reset bits in `MC13783_REG_POWER_CONTROL_2`, requests enabled button IRQs, and registers the input device keyed by `priv->keymap`. The IRQ handler reads the sense register and reports the matching key with optional polarity inversion.
- Risks: Entirely platform-data-driven; no DT path is visible. Error unwinding is manual and coupled to MC13xxx locking. Multiple buttons share one input device and a small keymap array, so consumers must rely on reported keycodes rather than button indices.
- Study notes: Understand this as a board-configurable wrapper over three PMIC interrupt sources. The probe logic primarily maps pdata flags to IRQ registration and PMIC debounce/reset bits.
