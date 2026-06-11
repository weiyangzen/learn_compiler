# Research: sources/bpf-next/drivers/media/usb/dvb-usb/opera1.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/opera1.c`
- Purpose: driver for the Opera1 DVB-S USB device, including FPGA firmware load, USB-wrapped I2C, voltage/stream/PID control, and custom RC parsing.
- Important symbols: `opera1_xilinx_rw()` is the core vendor-transfer helper with a special tuner handshake; `opera1_usb_i2c_msgxfer()` maps fake I2C addresses to vendor commands; `opera1_xilinx_load_firmware()` pushes FPGA bitstream chunks after checking a status byte.
- Frontend integration: attaches `stv0299` plus `dvb_pll` tuner, overrides `set_voltage`, custom symbol-rate routine, and enables large hardware PID filter tables (`pid_filter_count = 252`).
- RC handling: `opera1_rc_query()` reads 32 raw bytes, reconstructs a serial bitstream, searches for start markers, converts to RC5-style scancodes, and tracks repeat behavior via `last_key_pressed`.
- Device lifecycle: `opera1_probe()` conditionally loads extra FPGA firmware only on warm Opera1 IDs, then initializes via standard `dvb_usb_device_init()`.
- Risks: multiple fake I2C addresses represent non-I2C controls; this is clever but opaque. `opera1_i2c_xfer()` returns `num` even if an earlier message short-transferred, and control flows depend on many magic constants.
