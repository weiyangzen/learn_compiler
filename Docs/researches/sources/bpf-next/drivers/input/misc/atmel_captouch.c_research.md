# Research: sources/bpf-next/drivers/input/misc/atmel_captouch.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/atmel_captouch.c`
- Purpose: I2C capacitive touch button driver for an Atmel/ATmega-based controller using a custom register protocol.
- Important symbols: `atmel_read()` with address+length echo checking, `REG_KEY_STATE`, ISR `atmel_captouch_isr()`, and per-button `keycodes[]`.
- Dependencies: I2C core, DT properties, Linux input.
- Integration role: reads initial button state, creates an input device from DT key definitions, and reports changed bits on threaded IRQ.
- Risks: code counts elements from `"linux,keymap"` but reads actual codes from `"linux,keycodes"`, which looks inconsistent; `of_property_count_u32_elems()` is stored in `u32 num_btn`, so a negative error would wrap before later capping.
- Study notes: the transport is not plain SMBus register I/O; the device echoes register and length and the driver validates the echoed register byte.
