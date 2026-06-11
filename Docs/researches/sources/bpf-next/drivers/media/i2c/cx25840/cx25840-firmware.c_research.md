# Research: sources/bpf-next/drivers/media/i2c/cx25840/cx25840-firmware.c

Source group: `group-002133-365bbd7ab1cc`
Grouped report: `Docs/researches/groups/group-002133-365bbd7ab1cc_research.md`

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-firmware.c`
Purpose: firmware upload support for cx25840-family AV cores.

Important symbols/configuration: `FWSEND` limits each I2C firmware chunk to 48 bytes; `get_fw_name()` selects firmware image by model unless overridden by module parameter `firmware`; `start_fw_load()` and `end_fw_load()` manipulate download/addressing registers; `cx25840_loadfw()` requests firmware, streams it with leading bytes `{0x08, 0x02}`, restores cx2388x GPIO state, and verifies the loaded byte count via registers `0x800/0x801`.

Dependencies: kernel firmware loader, V4L2 logging, core I2C helpers from `cx25840-core.h`.

Integration role: invoked asynchronously from core init/reset flows via `cx25840_work_handler`, allowing long firmware uploads without blocking the calling path as severely.

Risks: upload success is checked only by matching the final firmware byte count to the chip-side address counter; there is no checksum validation. Failure paths during transfer release firmware but do not call `end_fw_load()`, so the device may remain in download mode after an error.

Study notes: note the different firmware names: `v4l-cx23885-avcore-01.fw`, `v4l-cx231xx-avcore-01.fw`, and `v4l-cx25840.fw`.
