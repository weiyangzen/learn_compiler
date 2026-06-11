# Research: sources/bpf-next/drivers/media/usb/dvb-usb/ttusb2.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/ttusb2.c`
- Purpose: driver for Technotrend/Pinnacle DVB USB boxes and clones, including TTUSB command framing, I2C bridge, RC5 remote support, and CI support for CT-3650.
- Important symbols: `ttusb2_msg()` implements the core `0xaa ... 0x55 ...` 64-byte protocol; `ttusb2_i2c_xfer()` layers I2C transactions over `CMD_I2C_XFER`; `tt3650_ci_*` functions mirror the CI support structure also seen in `pctv452e.c`; `tt3650_rc_query()` polls IR packets.
- Frontend/tuner integration: one property set binds DVB-S hardware (`tda10086` + `tda826x` + `lnbp21`), another reuses it for S-2400, and `ttusb2_properties_ct3650` models a dual-frontend CT-3650 with DVB-C (`tda10023`) and DVB-T (`tda10048`) plus shared `tda827x` tuners behind an I2C gate.
- Device setup: `ttusb2_identify_state()` treats missing manufacturer/product strings as cold state; `ttusb2_power_ctrl()` sends power commands twice, first with zero payload length and then with one-byte payload.
- Integration role: this file is the complete transport/board driver; its only companion header is protocol constants in `ttusb2.h`.
- Risks: the power-control double-send is non-obvious and lightly checked. `ttusb2_i2c_xfer()` assumes at most paired write/read semantics and warns, rather than handles, more complex multi-message sequences.
