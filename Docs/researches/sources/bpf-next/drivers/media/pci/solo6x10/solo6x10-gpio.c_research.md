# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-gpio.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-gpio.c`
- Purpose: programs board GPIO defaults and optionally exposes a reduced GPIO view through gpiolib.
- Important symbols/config:
  - `solo_gpio_mode()` writes `SOLO_GPIO_CONFIG_0/1` for GPIO 0-15 and extended GPIO 16-31.
  - `solo_gpio_config()` reserves GPIO 4/5 (`0x30`) for video reset, marks GPIO 0-3 as special video pins, GPIO 8-15 as relays, GPIO 16-31 as inputs.
  - With `CONFIG_GPIOLIB`, exported offsets map to physical pins 8-31 only.
- Dependencies/integration:
  - Uses `solo_reg_read/write()` against `SOLO_GPIO_*` registers.
  - `solo_gpio_init()` must run early because it resets video hardware and establishes relay/input direction.
- Risks:
  - `solo_gpio_init()` returns `-1` on `gpiochip_add_data()` failure instead of the real errno.
  - `solo_gpiochip_get()` always reads `SOLO_GPIO_DATA_IN`, even for relay outputs; that may not reflect the last driven output state.
  - GPIO 0-7 are intentionally hidden because the driver treats them as board-internal.
- Study notes:
  - Exit path clears `0x30` and re-runs full GPIO config, so teardown is not a no-op.
  - `get_direction()` returns Linux GPIO semantics (`1` input, `0` output), but only modes `0` and `1` are treated as valid.
