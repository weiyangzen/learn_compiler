# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.c`
- Purpose: common ABx500 GPIO+pinctrl driver implementing GPIO operations, pinmux, pinconf, DT parsing, IRQ mapping, and per-pin alternate-function programming for AB8500/AB8505-style PMIC GPIO blocks.
- Important symbols/config: GPIO register offsets (`AB8500_GPIO_SEL*`, `DIR*`, `OUT*`, `PUD*`, `IN*`, `ALTFUN`), runtime struct `abx500_pinctrl`, GPIO helpers `abx500_gpio_get_bit()` / `abx500_gpio_set_bits()`, mux helpers `abx500_set_mode()` / `abx500_pmx_set()`, DT helpers `abx500_dt_*`, and platform driver `abx500_gpio_driver`.
- Dependencies: ABx500 MFD register accessors, Linux GPIO/pinctrl/pinconf helpers, OF matching on `stericsson,ab8500-gpio` and `stericsson,ab8505-gpio`, and per-SoC descriptors from `pinctrl-ab8500.c` / `pinctrl-ab8505.c`.
- Integration role: this is the executable implementation; per-SoC files only provide tables. Probe chooses a SoC descriptor, registers a gpiochip, then registers pinctrl and maps GPIO-to-pin ranges.
- Risks: GPIO callbacks mix 0-based gpiochip offsets with 1-based hardware numbering in inconsistent ways (`abx500_gpio_get()` subtracts 1, while `set`/`direction_*` do not), which is a visible off-by-one hazard; `ABX500_ALT_C` programming writes `af.alt_bit2` twice instead of splitting across bit1/bit2, which looks suspicious; `abx500_find_pin_name()` may return `NULL`, yet config-map creation does not reject it before storing into `group_or_pin`.
- Study notes: the driver is an example of a pinctrl implementation where “GPIO mode” is not uniform across pins and must be looked up from per-range metadata (`abx500_pinrange.altfunc`).
