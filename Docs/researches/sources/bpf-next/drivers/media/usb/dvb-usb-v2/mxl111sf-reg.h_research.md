# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-reg.h

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-reg.h`
- Purpose: central register map and bit definitions for MxL111SF support code.
- Important symbols: demod status/TPS registers, MPEG/I2S transport registers, tuner IF and RF-power registers, IDAC controls, and v8 SPI register.
- Integration role: shared by demod, tuner, PHY, GPIO, and I2C code to avoid duplicated literal addresses.
- Risks: many registers are aliased for different field interpretations at the same address, so correct contextual use matters; v6 and v8 definitions coexist in one header.
- Study notes: this header is the quickest way to map “magic numbers” in the companion `.c` files back to hardware meaning.
