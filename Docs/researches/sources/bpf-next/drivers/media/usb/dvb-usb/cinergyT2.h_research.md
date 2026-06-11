# Research: sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2.h

Source group: `group-002249-e0c7e05a2c9f`
Grouped report: `Docs/researches/groups/group-002249-e0c7e05a2c9f_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/cinergyT2.h`
Purpose: Shared protocol/header for the Cinergy T2 driver and frontend.

Important symbols/configuration:
- Debug namespace and masks: `deb_info`, `deb_xfer`, `deb_pll`, `deb_ts`, `deb_err`, `deb_rc`, `deb_fw`, `deb_mem`, `deb_uxfer`.
- `DRIVER_NAME`.
- `enum cinergyt2_ep1_cmd`: command IDs for PID setup, stream control, tuner programming/status, scan, RC polling, sleep, and firmware version.
- Packed protocol structs:
  - `struct dvbt_get_status_msg`: status reply layout including `freq`, `bandwidth`, `tps`, `gain`, `snr`, `viterbi_error_rate`, `uncorrected_block_count`, and lock bits.
  - `struct dvbt_set_parameters_msg`: tune request layout.
- Exported frontend attach prototype.

Dependencies:
- Includes `linux/usb/input.h` and `dvb-usb.h`.

Integration role:
- Defines the on-wire command/message ABI used by both `cinergyT2-core.c` and `cinergyT2-fe.c`.

Risks:
- Uses `__attribute__((packed))`, so any protocol mismatch or host endianness handling bug would corrupt command/status parsing.
- Only some fields are explicitly typed as little-endian (`__le16`, `__le32`); others like `freq` and `rs_error_rate` are plain integers, so callers must know which fields need conversion.

Study notes:
- This header is the best entry point for reverse-engineering the Cinergy device protocol because it names commands and message layouts cleanly.
