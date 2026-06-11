# Research: sources/bpf-next/drivers/rtc/rtc-rx8025.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx8025.c`
SMBus RTC driver for Epson RX-8025/RX-8035 with time, date alarm, and digital offset calibration, plus a deprecated sysfs alias `clock_adjust_ppb`. Important elements are model-specific oscillator-stop polarity in `rx8025_is_osc_stopped()`, cached `ctrl1` and 12h/24h handling, `rx8025_check_validity()` / `reset_validity()`, and DIGOFF conversion in `read_offset()` / `set_offset()`. Study risks: the IRQ handler does not visibly write back `CTRL2` after clearing local flag bits, `tm_wday` is written on set but not reconstructed in `rx8025_get_time()`, and alarm resolution is minute-only by design.
