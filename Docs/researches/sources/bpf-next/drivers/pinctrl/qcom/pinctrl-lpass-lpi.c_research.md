# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.c`
- Purpose: generic LPASS LPI pinctrl+GPIO implementation used by LPASS/LPI variant drivers, handling muxing, generic pinconf, optional slew-rate control, GPIO operations, clock enablement, and pinctrl registration.
- Important symbols/configuration: `struct lpi_pinctrl` holds MMIO bases, two optional clocks (`core`, `audio`), a mutex, and an `ever_gpio` bitmap; `lpi_gpio_read()/write()` abstract per-pin register access and optionally use predefined pin offsets; `lpi_gpio_set_mux()` contains glitch-avoidance logic when first switching a pin into GPIO-output mode; `lpi_config_set()` implements pull/bias, drive strength, output level, and slew rate; `lpi_pinctrl_probe()` wires up pinctrl ops, gpiochip ops, resources, and clocks.
- Dependencies/integration: relies on the generic Linux pinctrl/pinconf/pinmux/gpio frameworks plus variant data from `pinctrl-lpass-lpi.h`. Variant-specific drivers are expected to supply `of_match` data and call `lpi_pinctrl_probe()/remove()`.
- Risks: `lpi_gpio_set()` and `lpi_gpio_direction_*()` route through `lpi_config_set()`, which defaults bias to “disable” and drive strength to `2`; setting only output level or direction therefore also rewrites other config fields. `PIN_CONFIG_INPUT_ENABLE` and `PIN_CONFIG_LEVEL` are both derived from the OE bit in `lpi_config_get()`, which is functional for direction checks but semantically coarse. Probe requires MMIO resource 1 unless `LPI_FLAG_SLEW_RATE_SAME_REG` is set.
- Study notes: the key runtime behavior is not table declaration but register mutation discipline. The first-time GPIO glitch prevention via `ever_gpio` is the most behaviorally important code path in the file.
