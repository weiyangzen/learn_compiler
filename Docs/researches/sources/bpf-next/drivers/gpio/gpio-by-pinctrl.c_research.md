# Research: sources/bpf-next/drivers/gpio/gpio-by-pinctrl.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-by-pinctrl.c`
Minimal bridge that exposes a GPIO controller backed entirely by pinctrl consumer operations rather than dedicated GPIO registers. The chip delegates direction/value/config work to `pinctrl_gpio_*` and `gpiochip_generic_config`, matches `scmi-pinctrl-gpio`, and depends on internal `gpiolib.h` plus pinctrl consumer APIs. Study point: visible code never sets `ngpio`, so successful registration relies on lower-layer behavior not shown here; functionality is only as complete as the pinctrl provider’s `get_config`/`set_config` implementation.
