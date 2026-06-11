# Research: sources/bpf-next/drivers/usb/misc/usb251xb.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usb251xb.c`
- Purpose: configuration driver for Microchip USB251xB/USB2422/USB2517 hub controllers over SMBus or as a platform-only reset/power sequencer.
- Important symbols: `struct usb251xb` mirrors the entire hub configuration register set plus control resources (`i2c`, regulator, reset GPIO). `struct usb251xb_data` captures per-chip product ID, port count, LED/battery-charging support. `usb251xb_connect()` serializes the register image into 256 bytes and writes it in 16-byte SMBus blocks.
- Configuration sources: `usb251xb_get_ofdata()` parses DT properties for power mode, over-current behavior, TT mode, string descriptors, disabled/non-removable ports, current limits, timing, lane swap, and `skip-config`. Product defaults come from `usb251xb_of_match[].data`.
- Hardware sequencing: `usb251xb_reset()` toggles reset GPIO with I2C bus locking when needed; `usb251xb_connect()` either attaches immediately (`skip_config`) or writes the full register image then sets `USB251XB_STATUS_COMMAND_ATTACH`.
- Dependencies/integration: uses regulator `vdd`, optional reset GPIO, OF/DT properties, I2C SMBus block writes, and can bind both as `i2c_driver` and `platform_driver`. PM disables regulator on suspend and reconnects on resume.
- Safety logic: `usb251x_check_gpio_chip()` detects the hazardous case where the reset GPIO controller sits on the same I2C bus segment as the hub, avoiding deadlock/corrupt strap sampling during reset.
- Risks: string handling mixes ASCII length fields with UTF-16LE payload generation; register image is always 256 bytes even when many fields are unused; incorrect DT properties silently fall back to defaults in many cases, so misconfiguration may be hard to spot.
- Study notes: most of the file is register-image assembly from DT. The two most important paths are `usb251xb_get_ofdata()` and the write loop in `usb251xb_connect()`.
