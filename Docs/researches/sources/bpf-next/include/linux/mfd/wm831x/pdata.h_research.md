# Research: sources/bpf-next/include/linux/mfd/wm831x/pdata.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/pdata.h`
- Purpose: platform-data contract for configuring WM831x subdevices before widespread DT-based probing.
- Important symbols: per-function pdata structs for backlight, backup charger, main battery charger, BuckV DVS, status LEDs, touchscreen, and watchdog; `enum wm831x_status_src` and `enum wm831x_watchdog_action` encode hardware policy choices.
- Important configuration: `struct wm831x_pdata` aggregates board-wide settings such as `pre_init`/`post_init` callbacks, `irq_cmos`, `disable_touch`, `soft_shutdown`, IRQ/GPIO base offsets, GPIO defaults, and regulator init-data arrays sized by `WM831X_MAX_*` constants.
- Dependencies/integration: references forward-declared `struct wm831x` and `struct regulator_init_data`; this is the glue between the MFD core and board code describing child devices and default regulator wiring.
- Risks: many fields are plain `int` with unit-sensitive comments (`mV`, `uA`, `mA`, minutes), so unit mistakes are easy; array indexing is positional (`LED1 = 0`, `DCDC1 = 0`, etc.), which couples board code tightly to internal numbering.
- Study notes: `WM831X_GPIO_CONFIGURE` appears to be a sentinel/config flag layered on top of `gpio_defaults[]`; BuckV pdata is specifically about hardware DVS handoff and GPIO-based state observation, not generic regulator configuration.
