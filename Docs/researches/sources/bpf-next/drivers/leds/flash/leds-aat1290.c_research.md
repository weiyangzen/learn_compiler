# Research: sources/bpf-next/drivers/leds/flash/leds-aat1290.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-aat1290.c`
- Purpose: GPIO-bitbanged flash/torch driver for the Skyworks AAT1290, exposing LED flash class plus optional V4L2 flash controls.
- Important symbols/configuration: `aat1290_as2cwire_write()` implements the device’s pulse protocol on `gpio_en_set` and `gpio_fl_en`. `struct aat1290_led_config_data` derives max torch current, flash current, timeout, external strobe capability, and max brightness. The driver uses a non-linear `mm_current_scale[]` for movie-mode brightness mapping.
- Dependencies/integration: platform driver matched by `"skyworks,aat1290"`; DT child must provide `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`. It registers a `led_classdev_flash` and optionally a `v4l2_flash` subdevice, with pinctrl-based host/ISP switching for external strobe.
- Risks/study notes: writing the flash safety timer can spuriously turn torch mode on, so timeout updates are deferred until actual strobe; that hardware quirk drives much of the callback design. The driver resets `brightness` and `movie_mode` after flash events because the part loses that state. It manually frees `mm_current_scale` when V4L2 is disabled, which makes the conditional lifetime handling worth tracing.
