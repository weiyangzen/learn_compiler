# Research: sources/bpf-next/drivers/rtc/rtc-pcap.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcap.c`
- Purpose: RTC driver for Motorola EZX PCAP PMIC/companion hardware, using day counters plus seconds-since-midnight registers.
- Important symbols: `struct pcap_rtc`, PCAP register names `RTC_TOD`, `RTC_DAY`, alarm counterparts `TODA`/`DAYA`, shared IRQ handler `pcap_rtc_irq()`.
- Dependencies/integration: child platform device of the `ezx-pcap` MFD, IRQ numbers derived by `pcap_to_irq()`, RTC core.
- Risks: `read_alarm()` does not expose `enabled` or `pending`; enabling/disabling alarms is implemented by masking Linux IRQ delivery rather than programming separate hardware control bits in this file; no wakeup-device setup is present.
- Study notes: timer and alarm interrupts are distinct PCAP IRQs mapped to `RTC_UF` and `RTC_AF`; time range is limited by a 14-bit day field.
