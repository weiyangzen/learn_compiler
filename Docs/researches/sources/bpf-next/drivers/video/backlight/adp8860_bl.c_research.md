# Research: sources/bpf-next/drivers/video/backlight/adp8860_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/adp8860_bl.c`
- I2C backlight driver for ADP8860/8861/8863 that also optionally exposes independent sink LEDs via the LED class subsystem.
- Key symbols/config: extensive register definitions mirror the chip datasheet; `adp8860_bl_setup()` initializes brightness tables, ALS thresholds, fade config, and device mode; `adp8860_led_probe()` registers per-sink LEDs and uses workqueues because I2C writes may sleep.
- Risks/study notes: behavior varies by manufacturer ID (`ADP8860_MANUFID`, `ADP8861_MANUFID`, `ADP8863_MANUFID`) and platform data flags (`en_ambl_sens`, `gdwn_dis`, LED assignments); sysfs ambient-light controls bypass strong range validation, and LED/backlight resource partitioning relies on pdata bitmasks being correct.
