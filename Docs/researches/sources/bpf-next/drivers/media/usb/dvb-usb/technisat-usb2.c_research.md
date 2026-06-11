# Research: sources/bpf-next/drivers/media/usb/dvb-usb/technisat-usb2.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/technisat-usb2.c`
- Purpose: driver for the Technisat SkyStar USB HD DVB-S/S2 device, including bulk-message I2C, raw IR capture/decoding, LED control, EEPROM MAC validation, and STV090x/STV6110x frontend setup.
- Important symbols: `struct technisat_usb2_state` stores delayed LED work, power state, last scan code, and a shared 64-byte buffer; `technisat_usb2_i2c_access()` tunnels I2C over bulk endpoint `0x01`; `technisat_usb2_set_led()` and `technisat_usb2_green_led_control()` implement status LED policy; `technisat_usb2_get_ir()` feeds rc-core raw events.
- Frontend integration: `technisat_usb2_frontend_attach()` attaches `stv090x`, then `stv6110x`, copies the returned tuner control callbacks into a global config object, sets IF clock routing by vendor request, and overrides voltage control via demod GPIOs.
- Firmware/state detection: `technisat_usb2_identify_state()` probes firmware version by vendor request instead of relying on separate cold/warm USB IDs.
- RC handling: the device exposes raw timing bytes; the driver converts them to `ir_raw_event` pulse/space durations and uses `RC_DRIVER_IR_RAW`, not protocol-specific scancode polling.
- Risks: `technisat_usb2_stv090x_config` is a mutable static config object patched at runtime, which is workable for one-device assumptions but not elegant. Shared `state->buf` is used for unrelated LED/IR operations and relies on `i2c_mutex` for serialization.
