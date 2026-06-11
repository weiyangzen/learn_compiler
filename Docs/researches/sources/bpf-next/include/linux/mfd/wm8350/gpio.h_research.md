# Research: sources/bpf-next/include/linux/mfd/wm8350/gpio.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/gpio.h`
- Purpose: GPIO register map, function multiplexing definitions, configuration API, and GPIO-child state for WM8350.
- Important symbols: GPIO register addresses, per-pin alternate function constants for GPIO0-12, generic config enums (`DIR`, active level, pull, invert, debounce), register bit masks for debounce/pull/intmode/direction/function/status, API `wm8350_gpio_config()`, and logical IRQ macro `WM8350_IRQ_GPIO(x)`.
- Important configuration: each pin has a constrained mux table mixing GPIO with PMIC-specific roles like `PWR_ON`, `LDO_EN`, `32KHZ`, `RTC_OUT`, `MICDET`, `OPCLK_OUT`, `ALTSCL`, and `ALTSDA`; register layout is mostly one bit per GPIO, with mux fields packed 4 per register.
- Dependencies/integration: includes `<linux/platform_device.h>`, forward-declares `struct wm8350`, and is embedded in `struct wm8350` via `struct wm8350_gpio`.
- Risks: alternate function definitions are pin-specific and numerically overloaded, so a function value valid on one GPIO is not portable to another; naming like `CFG` in polarity/type register is terse and implementation-dependent.
- Study notes: `WM8350_IRQ_GPIO(x)` maps GPIO interrupts onto the PMIC internal IRQ namespace starting at 50, which matches the high end of the IRQ numbering defined in `core.h`.
