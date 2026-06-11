# Research: sources/bpf-next/drivers/input/touchscreen/auo-pixcir-ts.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/auo-pixcir-ts.c`
- Purpose: I2C driver for AUO/PIXCIR in-cell touchscreens supporting up to two contacts plus optional wake-from-suspend behavior.
- Important symbols/config:
  - Register definitions cover coordinate bytes, touch area, interrupt config, and power mode.
  - `struct auo_pixcir_ts` stores I2C/input/GPIO handles, coordinate maxima, and a `touch_ind_mode` flag controlling IRQ-thread looping.
  - `auo_pixcir_int_config()` selects among controller interrupt modes; probe defaults to `AUO_PIXCIR_INT_TOUCH_IND`.
- Dependencies/integration:
  - Uses I2C SMBus block reads/writes, GPIO descriptors, input MT, waitqueues, OF/property parsing, and PM wake handling.
  - Probe requires `x-size`/`y-size`, obtains INT and reset GPIOs, reads firmware version, configures interrupt mode, requests IRQ, stops the device into deep sleep, then registers input.
- Runtime behavior:
  - IRQ thread can either process one sample or loop until pen-up in touch-indicate mode, polling the interrupt GPIO between reads.
  - Reports multitouch via `input_mt_sync()` and also mirrors the first finger to legacy single-touch ABS axes.
- Risks:
  - Uses older type-B-incompatible MT reporting style (`input_mt_sync`) instead of slots; intentional, but worth noting when comparing drivers.
  - `auo_pixcir_collect_data()` treats any out-of-range coordinate as zero, which can silently drop a contact rather than flag a transport error.
  - Suspend/resume behavior depends heavily on whether the device is marked wake-capable.
- Study notes: notable for combining dual-touch legacy reporting with controller-side interrupt-mode control and explicit sleep/deep-sleep transitions.
