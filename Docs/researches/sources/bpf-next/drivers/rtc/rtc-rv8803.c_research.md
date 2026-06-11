# Research: sources/bpf-next/drivers/rtc/rtc-rv8803.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rv8803.c`
I2C/SMBus RTC driver for Micro Crystal/Epson `rv8803`, `rv8804`, `rx8803`, and `rx8900`, notable for its retry wrappers that handle a documented short NACK window during internal updates. Major symbols are the `rv8803_read_*`/`write_*` helpers, `rv8803_regs_init()`/`regs_reset()`/`regs_configure()` for post-loss recovery, `alarm_invalid` corruption detection in `rv8803_get_alarm()`, and `rx8900_trickle_charger_init()` for RX8900 backup behavior. Integration includes optional IRQ/wakeup wiring, one-byte RTC nvmem, and OF properties like `epson,vdet-disable` and `trickle-diode-disable`; the main code-reading risk is that `rv8803->ctrl` is used as a software cache for alarm/UIE/TIE state but is not obviously synchronized from hardware in probe.
