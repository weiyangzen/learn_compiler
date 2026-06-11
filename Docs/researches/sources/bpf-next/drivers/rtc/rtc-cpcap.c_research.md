# Research: sources/bpf-next/drivers/rtc/rtc-cpcap.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-cpcap.c`
- Purpose: Motorola CPCAP PMIC RTC driver using regmap, absolute day+time-of-day encoding, alarm IRQ, and explicit masking of an otherwise-unused 1 Hz IRQ.
- Important symbols/config: `struct cpcap_time` splits seconds into `day`, `tod1`, `tod2`; conversion helpers `cpcap2rtc_time()`/`rtc2cpcap_time()`; vendor-specific set-time sequencing distinguishes `CPCAP_VENDOR_ST` from others.
- Dependencies/integration/risk notes: depends on parent MFD regmap, platform IRQs, RTC core, and wakeup capability; `read_time()` double-reads `TOD2` to detect rollover, while `set_time()` disables both alarm and update IRQs around writes; driver returns raw regmap error codes in some paths and `-EIO` in others, so failure reporting is mixed.
