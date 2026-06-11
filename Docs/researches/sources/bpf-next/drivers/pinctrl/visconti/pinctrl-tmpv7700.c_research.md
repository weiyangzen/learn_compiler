# Research: sources/bpf-next/drivers/pinctrl/visconti/pinctrl-tmpv7700.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-tmpv7700.c`
Purpose: TMPV7700-specific Visconti pinctrl frontend. It defines pins, mux groups/functions, GPIO mux fallback data, an MMIO unlock sequence, and a probe wrapper.

Important symbols/configuration: Register offsets `REG_PINMUX1..5`, drive/pull control registers, and unlock registers/key are defined locally. `pins_tmpv7700[]` describes 35 pins with register offsets/shifts for drive and pull. `groups_tmpv7700[]` encodes mux masks and values for I2C, SPI, UART, PWM, and PCM interfaces. `functions_tmpv7700[]` exposes those groups as mux functions. `gpio_mux_tmpv7700[]` defines the “GPIO mode” register mask for pins 0..31; `.val = 0` means GPIO is selected by clearing the relevant mux bits. `tmpv7700_pinctrl_unlock()` writes a magic number before pinctrl use. DT compatible is `toshiba,tmpv7708-pinctrl`.

Dependencies/integration: Uses the generic Visconti runtime via `visconti_pinctrl_probe()`. Registration is via `arch_initcall()` and `platform_driver_register()`, not `builtin_platform_driver`.

Risks/study notes: `gpio_mux_tmpv7700[]` only contains 32 entries, while `pins_tmpv7700[]` has 35 pins; if pins 32..34 are ever requested as GPIOs, the common `gpio_mux[pin]` indexing would go out of bounds. The DT compatible says `tmpv7708`, while the driver/Kconfig say `tmpv7700`; that may be intentional family naming, but it is worth verifying against bindings.
