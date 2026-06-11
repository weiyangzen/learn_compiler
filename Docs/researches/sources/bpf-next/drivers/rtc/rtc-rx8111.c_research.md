# Research: sources/bpf-next/drivers/rtc/rtc-rx8111.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx8111.c`
Regmap-field-based I2C driver for Epson RX8111 with a narrow feature set: time read/set and voltage-status ioctl, while explicitly clearing `RTC_FEATURE_ALARM`. The most relevant code is the `rx8111_regfields[]` table, `rx8111_read_time()` status gating on `XST`, `VLF`, and `STOP`, and `rx8111_set_time()` which clears invalidity flags before stopping the clock, writing the time block, and restarting it. Integration is clean and modern (`devm_regmap_field_alloc`, `devm_rtc_allocate_device`), but most of the chip’s richer register map (alarm, timer, timestamp, power-switch control) is currently just described, not surfaced.
