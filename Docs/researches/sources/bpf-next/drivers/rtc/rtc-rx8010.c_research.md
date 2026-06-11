# Research: sources/bpf-next/drivers/rtc/rtc-rx8010.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx8010.c`
I2C regmap driver for Epson RX-8010 SJ with time, alarm, optional IRQ, and VLF ioctl support. Core symbols are `rx8010_init()` (reserved-register setup plus flag cleanup), cached `ctrlreg` state, `rx8010_irq_1_handler()` for AF/TF/UF dispatch, and alarm programming that switches `EXT.WADA` to date mode and uses `RX8010_ALARM_AE` as the “don’t care” marker. Visible risks are weekday encoding/decoding conventions that rely on bitmasks plus `ffs()`, a write path that only bulk-writes two alarm bytes before separately programming day/AE, and the absence of any nvmem or offset support despite nearby user-register space.
