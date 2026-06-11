# Research: sources/bpf-next/drivers/rtc/rtc-imx-sm-bbm.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-imx-sm-bbm.c`
Purpose: SCMI-based RTC/alarm driver using the NXP IMX BBM protocol. Important symbols: protocol ops `rtc_time_get/set` and `rtc_alarm_set`, notifier callback `scmi_imx_bbm_rtc_notifier()`, and `smci_imx_bbm_rtc_ops` as the RTC interface. Dependencies/integration: generic SCMI device framework plus vendor `scmi_imx_protocol.h`, RTC core, SCMI event registration. Risks/study notes: no `read_alarm()` path, and `alarm_irq_enable()` only implements disable because enabling is implicit in `set_alarm()`; the design assumes SCMI event delivery is the only source of alarm completion.
