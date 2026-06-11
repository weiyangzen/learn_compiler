# Research: sources/bpf-next/include/linux/platform_data/media/timb_radio.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/media/timb_radio.h`
Purpose: Timberdale radio platform data. Key symbols: `struct timb_radio_platform_data { i2c_adapter, *tuner, *dsp }`. Depends on `linux/i2c.h`; integration role is pointing the radio driver at tuner/DSP child devices on a chosen I2C adapter. Risks/study: child `i2c_board_info` ownership and lifetime are external.
