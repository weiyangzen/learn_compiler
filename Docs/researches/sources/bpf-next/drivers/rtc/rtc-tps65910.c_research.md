# Research: sources/bpf-next/drivers/rtc/rtc-tps65910.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-tps65910.c`
- Purpose/integration: TPS65910 PMIC RTC driver with BCD time/alarm registers, interrupt support, and crystal compensation exposed through RTC offset APIs.
- Key symbols/deps: `tps65910_rtc_read_time()` first latches live counters via `GET_TIME`, `set_time()` stops/restarts RTC around bulk writes, `tps65910_rtc_set_calibration()/get_calibration()` map two-byte compensation registers to signed calibration and then to ppb in `read_offset/set_offset`; depends on parent `tps65910` regmap/MFD, threaded IRQs, PM sleep.
- Risks/study notes: compensation math swaps sign to match RTC offset API semantics and rejects prohibited/out-of-range values; alarm availability is conditional on IRQ acquisition, otherwise the driver clears the RTC alarm feature bit.
