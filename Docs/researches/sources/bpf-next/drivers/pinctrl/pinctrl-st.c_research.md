# Research: sources/bpf-next/drivers/pinctrl/pinctrl-st.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-st.c`
- STMicroelectronics SoC pinctrl/GPIO driver for banked PIO blocks, combining muxing, per-pin packed pinconf state, optional retime programming, gpiochip registration, and GPIO IRQ handling.
- Main abstractions are `struct st_pinctrl`, per-bank `struct st_gpio_bank`, and `struct st_pio_control`; SoC-specific layout comes from `struct st_pctl_data` (`rt_style`, delay tables, and syscfg register offsets for `alt/oe/pu/od/rt`).
- Pin configuration is encoded into a custom opaque `unsigned long` bit layout (`ST_PINCONF_*` macros) carrying OE/PU/OD plus retime fields; retime programming has two hardware styles handled by `st_pinconf_set/get_retime_{packed,dedicated}()`.
- DT parsing is bespoke: controller children that are `gpio-controller` become banks, other children become mux “functions”, and their grandchildren contain `st,pins` properties encoded as `<bank offset mux direction [rt_type rt_delay rt_clk]>`; syscfg access goes through a shared `regmap` from `st,syscfg`.
- GPIO IRQ support is notable: hardware only supports level detection, so edge IRQs are emulated in software via `irq_edge_conf`, `REG_PIO_PCOMP`, and `__gpio_irq_handler()` toggling comparison polarity after each observed level.
- Risks/study notes: `st_gpio_get_direction()` uses `unsigned long config` without visible initialization before `st_pinconf_get_direction()` packs bits into it; many `regmap_field_read()` return values are ignored; DT parsing trusts calculated pins and custom packed config values heavily, so this file is easiest to study by following `st_pctl_probe_dt()` -> `st_pctl_parse_functions()` -> `st_pctl_dt_parse_groups()`.
