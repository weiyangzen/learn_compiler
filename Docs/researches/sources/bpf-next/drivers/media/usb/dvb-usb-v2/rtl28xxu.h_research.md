# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/rtl28xxu.h

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/rtl28xxu.h`
- Purpose: shared header for the RTL28xxU driver, including register maps, USB command encodings, tuner/slave-demod enums, and per-device state.
- Important symbols: `struct rtl28xxu_dev`, `struct rtl28xxu_req`, `enum rtl28xxu_chip_id`, `enum rtl28xxu_tuner`, command index macros `CMD_*`, and the large SYS/USB/IR register maps.
- Integration role: central contract between the bridge code and attached demod/tuner logic.
- Risks: comment explicitly notes the tuner enum must stay synchronized with the rtl2832 demod driver; `struct rtl28xxu_dev` mixes mutually exclusive platform data via a union, so chip-type discrimination must be correct.
- Study notes: the register map makes clear that RTL2832 IR support is memory-mapped inside the same USB control space, which explains why RC handling lives in the bridge driver.
