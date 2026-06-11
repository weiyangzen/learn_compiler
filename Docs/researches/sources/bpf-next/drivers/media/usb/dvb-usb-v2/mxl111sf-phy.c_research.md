# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.c`
- Purpose: low-level PHY/device-mode programming for the MxL111SF core.
- Important symbols: `mxl111sf_init_tuner_demod()` register script, `mxl1x1sf_soft_reset()`, `mxl1x1sf_set_device_mode()`, `mxl111sf_config_mpeg_in()`, `mxl111sf_init_i2s_port()`, `mxl111sf_config_spi()`, `mxl111sf_idac_config()`.
- Dependencies: register constants from `mxl111sf-reg.h`; raw register helpers from `mxl111sf.c`.
- Integration role: used by the main driver to switch between SoC vs tuner mode, configure TS/I2S/SPI ingress, enable USB output, and steer RF path via IDAC.
- Risks: page switching via register `0x00` is manual and stateful; most programming is opaque hardware tuning data; callers must provide correct mode/polarity combinations or transport will be miswired.
- Study notes: this file is the hardware setup layer beneath both demod and tuner attachments.
