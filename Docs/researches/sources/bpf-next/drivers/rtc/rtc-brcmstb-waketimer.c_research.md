# Research: sources/bpf-next/drivers/rtc/rtc-brcmstb-waketimer.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-brcmstb-waketimer.c`
- Purpose: Broadcom STB wake timer exposed as an RTC, with absolute-second timekeeping, alarm delivery, suspend wake, and power-off wake arming.
- Important symbols/config: `struct brcmstb_waketmr`, counter/alarm/prescaler registers, dual IRQ model (`wake_irq` and optional `alarm_irq`), reboot notifier, PM callbacks, and `wktmr_read()` for consistent counter/prescaler snapshots.
- Dependencies/integration/risk notes: depends on platform MMIO, optional clock, IRQs, PM wake, reboot notifier, and RTC core; `brcmstb_waketmr_clear_alarm()`/`alarm_enable()` carefully balance IRQ disable/enable state with `alarm_expired`; alarm state is software-tracked (`rtc_alarm`, `alarm_en`) and could be subtle around late interrupts and wakeup-policy branches.
