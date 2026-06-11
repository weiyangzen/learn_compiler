# Research: sources/bpf-next/drivers/mfd/wm8350-gpio.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm8350-gpio.c`
- Purpose: GPIO configuration helpers for WM8350, wrapping the device’s register-locked pinmux and pin-control fields.
- Important symbols/config: helpers program direction, debounce, function mux, pull-up/down, polarity, and invert; `gpio_set_func()` maps GPIO 0-12 into four `WM8350_GPIO_FUNCTION_SELECT_*` registers; `wm8350_gpio_config()` composes the full configuration sequence and is exported.
- Dependencies/integration: uses core lock/unlock and regmap wrappers from `wm8350-core.c`; relies on GPIO-related register and enum macros from the WM8350 headers.
- Risks: function selection only covers GPIOs 0-12 in visible code; most helper failures are collapsed to `-EIO`, so precise hardware failure causes are lost; configuration is a multi-step sequence without rollback if a later step fails.
- Study notes: protected registers require explicit `wm8350_reg_unlock()/lock()` around direction/function changes, which is why only some helpers manipulate the hardware lock.
