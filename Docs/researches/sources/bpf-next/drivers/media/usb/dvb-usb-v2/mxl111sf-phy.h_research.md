# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.h

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.h`
- Purpose: exported PHY-control API for MxL111SF support modules.
- Important symbols: reset, mode-switch, USB-output, MPEG/I2S/SPI, and IDAC configuration prototypes.
- Integration role: consumed mainly by `mxl111sf.c` and `mxl111sf-tuner.c`.
- Study notes: exposes board/transport setup, not frontend policy.
