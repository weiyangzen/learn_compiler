# Research: sources/bpf-next/drivers/watchdog/stmp3xxx_rtc_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/stmp3xxx_rtc_wdt.c`
Thin wrapper around platform data callbacks for the RTC-based watchdog on STMP3xxx/i.MX23/28, where actual hardware control is delegated to `struct stmp3xxx_wdt_pdata->wdt_set_timeout()`. The driver’s main work is scaling timeout seconds by `WDOG_TICK_RATE`, exposing simple `start/stop/set_timeout`, clamping the module-param heartbeat, and stopping on halt/poweroff via a reboot notifier while leaving it running on `SYS_DOWN`. Integration is minimal platform-driver plus devm watchdog registration; the primary study point is that the real hardware behavior is external to this file, so conclusions about programming semantics must stop at the platform-data boundary.
