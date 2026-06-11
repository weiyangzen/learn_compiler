# Research: sources/bpf-next/drivers/rtc/rtc-stk17ta8.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-stk17ta8.c`
- Purpose/integration: Simtek STK17TA8 RTC/NVRAM platform driver with optional alarm IRQ and RTC-backed NVMEM region.
- Key symbols/deps: `stk17ta8_rtc_read_time()/set_time()` use `RTC_READ/RTC_WRITE` flags around BCD registers including a separate century byte; `stk17ta8_rtc_update_alarm()` programs masked alarm bytes and interrupt enable; `devm_rtc_nvmem_register()` exposes battery-backed RAM before the RTC register window.
- Risks/study notes: continuous-read mitigation is a crude `msleep(1)` when the same jiffy repeats; alarm behavior multiplexes update and alarm events through wildcard seconds alarm bytes, so understanding `irqen` and `RTC_UF` interactions matters.
