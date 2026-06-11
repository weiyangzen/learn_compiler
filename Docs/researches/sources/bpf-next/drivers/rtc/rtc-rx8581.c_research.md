# Research: sources/bpf-next/drivers/rtc/rtc-rx8581.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx8581.c`
Regmap I2C RTC driver for Epson RX8581 and RX8571, sharing time logic but selecting register-window and nvmem behavior from `struct rx85x1_config`. The driver’s key pattern is the `UF`-clearing stable-read loop in `rx8581_rtc_read_time()`, `STOP`-guarded bulk writes in `rx8581_rtc_set_time()`, and variant-specific nvmem backends: one-byte RAM on RX8581 vs a 16-byte user-RAM window on RX8571. Integration is limited to time plus nvmem, with OF match data selecting config; visible constraints are no alarm support here and a fixed `2000..2099` year model.
