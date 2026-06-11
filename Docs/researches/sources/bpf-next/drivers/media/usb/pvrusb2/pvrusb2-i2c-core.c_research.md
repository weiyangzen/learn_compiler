# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.c`
- Purpose: implements the device’s custom I2C adapter on top of FX2 USB commands, including IR emulation and hardware-specific address hacks.
- Important symbols/configuration: module params `i2c_scan`, `ir_mode[]`, `disable_autoload_ir_video`; low-level ops `pvr2_i2c_write/read/basic_op`; special handlers `i2c_24xxx_ir`, `i2c_hack_wm8775`, `i2c_hack_cx25840`, `i2c_black_hole`; adapter entrypoints `pvr2_i2c_xfer`, `pvr2_i2c_functionality`; setup/teardown `pvr2_i2c_core_init/done`.
- Dependencies: Linux I2C core, IR keyboard I2C helpers, FX2 command protocol, `pvr2_hdw` internal command buffer and lock.
- Integration role: bridges V4L2 subdevice probing/control to this USB hardware; also auto-binds IR receiver/transceiver I2C clients.
- Risks: adapter only supports a narrow subset of I2C transaction shapes; unsupported probe patterns fail intentionally. The cx25840 hack can permanently disable access and render hardware unusable if a wedge signature is detected.
- Study notes: the `hdw->i2c_func[address]` dispatch table is the key abstraction; hardware quirks are encoded as per-address function overrides rather than generic I2C behavior.
