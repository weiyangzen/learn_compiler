# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvbsky.c

Source group: `group-002247-51405d1538a4`
Grouped report: `Docs/researches/groups/group-002247-51405d1538a4_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvbsky.c`
- Purpose: dvb-usb-v2 driver for several DVBSky/TechnoTrend/MyGica USB devices, supporting satellite and terrestrial/cable variants, USB bulk command transport, I2C bridging, RC polling, GPIO/LNB control, CI via `sp2`, and frontend-specific hook logic.
- Important symbols/config: `struct dvbsky_state` stores in/out control buffers plus saved frontend hooks; `dvbsky_usb_generic_rw()` wraps `dvb_usbv2_generic_rw_locked()` using those buffers; `dvbsky_i2c_xfer()` implements the device command protocol; attach functions (`dvbsky_s960_attach`, `dvbsky_s960c_attach`, `dvbsky_t680c_attach`, `dvbsky_t330_attach`, `dvbsky_mygica_t230c_attach`) construct different demod/tuner/CI stacks; `dvbsky_identify_state()` is really board reset, always returning `WARM`.
- Dependencies/integration: uses `m88ds3103`, `ts2020`, `sp2`, `si2168`, `si2157`, RC core, and dvb-usb bulk helpers; all variants share the same `dvbsky_i2c_algo`, stream control, and detach path but swap device properties and USB IDs.
- Risks: reset sequencing depends on product ID and hard-coded GPIO masks; frontend hook replacement (`set_voltage`, `read_status`) must stay consistent with the attached demod; CI access uses opaque USB commands `0x70/0x71`.
- Study notes: this file shows strong reuse through multiple `dvb_usb_device_properties` instances; the major variance is in attach/reset details rather than in transport or core lifecycle.
