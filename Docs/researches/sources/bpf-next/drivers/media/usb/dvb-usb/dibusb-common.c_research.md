# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-common.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-common.c`
- Purpose: common transport helpers for older `dibusb`-based receivers: streaming control, PID filter dispatch, USB power control, custom I2C adapter, EEPROM byte read, and legacy NEC remote polling.
- Important symbols: `dibusb_streaming_ctrl`, `dibusb_pid_filter`, `dibusb_pid_filter_ctrl`, `dibusb_power_ctrl`, `dibusb2_0_streaming_ctrl`, `dibusb2_0_power_ctrl`; low-level `dibusb_i2c_msg` and `dibusb_i2c_xfer`; exported `dibusb_i2c_algo`; `rc_map_dibusb_table[]`; `dibusb_rc_query`.
- Dependencies: depends on `struct dibusb_state`/protocol constants from `dibusb.h`, generic bulk helpers `dvb_usb_generic_rw/write`, Linux I2C, kmalloc/kfree, and DVB USB remote helpers like `dvb_usb_nec_rc_key_to_event`.
- Integration role: shared backend for `dibusb-mb.c` and `dibusb-mc.c`; device property tables in those files plug these exported helpers directly into `streaming_ctrl`, `pid_filter`, `power_ctrl`, `i2c_algo`, and remote handling.
- Risks: I2C implementation is intentionally limited and contains EEPROM-specific guard logic; dynamic allocation on hot paths (`kmalloc` per op) is simple but not cheap; PID callbacks ignore some return values; remote map size is hard-coded elsewhere.
- Study notes: the key architectural split is “board-specific device tables elsewhere, protocol transport here.” The I2C path is the most reusable piece to trace first.
