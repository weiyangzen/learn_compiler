# Research: sources/bpf-next/drivers/video/fbdev/riva/rivafb-i2c.c

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/rivafb-i2c.c`
Purpose: DDC/EDID support for rivafb using bit-banged I2C over VGA CRTC GPIO-like registers.

Important symbols/configuration:
- GPIO callbacks: `riva_gpio_setscl`, `riva_gpio_setsda`, `riva_gpio_getscl`, `riva_gpio_getsda`.
- Bus setup/teardown: `riva_setup_i2c_bus()`, `riva_create_i2c_busses()`, `riva_delete_i2c_busses()`.
- Probe helper: `riva_probe_i2c_connector()` returning EDID via `fb_ddc_read()`.

Dependencies:
- Linux I2C core and `i2c-algo-bit`.
- `rivafb.h` for `struct riva_par` and channel storage.
- VGA register access macros from `riva_hw.h`.
- `../edid.h` for framebuffer EDID helpers.

Integration role:
- Optional EDID backend used by `fbdev.c` when OF EDID is unavailable.
- Builds three hardcoded buses (`0x36`, `0x3e`, `0x50`) and lets higher-level code probe them in order.

Risks:
- Bus wiring is entirely hardcoded; unsupported board layouts will simply fail detection.
- Timing is fixed (`udelay=40`, timeout `2ms`) and may be marginal on slow or unusual hardware.
- Registration failure is signaled by nulling `chan->par`, so callers must honor that sentinel.

Study notes:
- This is deliberately narrow: it only provides DDC transport, not policy. EDID parsing and mode selection stay in `fbdev.c`.
