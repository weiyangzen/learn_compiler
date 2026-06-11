# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.c`
- Purpose: generic GPIO register programming for AMD display DC GPIO pins: save/restore pin state, open/close, read/write values, and switch modes.
- Important symbols: `store_registers`/`restore_registers` snapshot `MASK/A/EN`; `dal_hw_gpio_open` saves HW state before reconfiguring; `dal_hw_gpio_config_mode` maps `GPIO_MODE_*` to register writes; `GPIO_MODE_FAST_OUTPUT` uses `EN` toggling with `A` grounded for faster DDC-style signaling.
- Dependencies: relies on `reg_helper.h` macros (`REG_GET`, `REG_UPDATE`), `gpio_regs.h` register layout, and `hw_gpio.h` container/base types.
- Integration role: this is the common implementation used by derived GPIO types such as HPD, with higher layers accessing it through `struct hw_gpio_pin`.
- Risks/study notes: `GPIO_MODE_OUTPUT` and `GPIO_MODE_FAST_OUTPUT` do not explicitly set `EN` in `dal_hw_gpio_config_mode`, so enable behavior is delegated elsewhere or encoded in later writes; mux save/restore is stubbed out with TODOs, so future mux-enabled GPIOs need extra handling.
