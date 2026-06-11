# Research: sources/bpf-next/drivers/media/usb/gspca/zc3xx-reg.h

Source group: `group-002263-81a228bc1599`
Grouped report: `Docs/researches/groups/group-002263-81a228bc1599_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/zc3xx-reg.h`
- Purpose: register alias header for ZC3XX/ZC030x-family devices, giving symbolic names to the bridge’s control, sensor, image-processing, EEPROM, and auto-exposure/white-balance register map.
- Important symbols/configuration: grouped `#define`s cover system control, frame geometry, I2C/sensor interface, color/gamma matrices, gain/AE/AWB state, sharpening, dead-pixel, and EEPROM registers; comments document matrix semantics and some uncertain areas.
- Dependencies: intended for inclusion by implementation files that program ZC3XX hardware; it contains no code, only numeric register constants.
- Integration role: serves as the ABI layer between driver code and bridge register addresses, making sensor-windowing, AWB/AE, gain, gamma, and color-matrix code readable and less error-prone.
- Risks: names are descriptive but not authoritative; comments explicitly say aliases came from another driver, so semantic accuracy depends on reverse-engineered sources; there is no type safety, grouping enforcement, or helper API.
- Study notes: useful as a map when reading ZC3XX drivers; the most informative blocks are the sensor/I2C region (`0x0080`-`0x0096`), auto-correction/AE/AWB region (`0x0180`+), and color/gamma matrix ranges (`0x010a`+, `0x0120`+, `0x0140`+).
