# Research: sources/bpf-next/drivers/rtc/rtc-imx-sc.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-imx-sc.c`
Purpose: RTC/alarm driver for i.MX system-controller firmware, with reads/alarms via SCU RPC and time setting via an SMC call. Important symbols: RPC message structs, `imx_sc_rtc_{read,set}_time()`, `imx_sc_rtc_set_alarm()`, global notifier `imx_sc_rtc_alarm_sc_notifier`, and global handles `rtc_ipc_handle` / `imx_sc_rtc`. Dependencies/integration: IMX SCU IPC APIs, ARM SMCCC, RTC core, firmware IRQ group enable/notify APIs. Risks/study notes: the global static handle/device pointers imply a singleton assumption; there is no `read_alarm()` implementation; wake/alarm delivery is entirely firmware-notifier driven.
