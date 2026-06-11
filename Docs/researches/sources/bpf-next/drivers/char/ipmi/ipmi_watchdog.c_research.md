# Research: sources/bpf-next/drivers/char/ipmi/ipmi_watchdog.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_watchdog.c`
- Purpose: Linux watchdog driver implemented on top of the IPMI watchdog timer commands.
- Important configuration: module params include `ifnum_to_use`, `timeout`, `pretimeout`, `panic_wdt_timeout`, `action`, `preaction`, `preop`, `start_now`, and `nowayout`; string params are parsed through custom `kernel_param_ops`.
- Core logic: `_ipmi_set_timeout()` builds `IPMI_WDOG_SET_TIMER` requests with action/pretimeout fields, sends them synchronously, and optionally forces a heartbeat; `_ipmi_heartbeat()` issues `IPMI_WDOG_RESET_TIMER`, with retry logic if the BMC lost watchdog state (`IPMI_WDOG_TIMER_NOT_INIT_RESP`).
- User-facing integration: exposes `/dev/watchdog` through `miscdevice`, handles standard watchdog ioctls/read/write/poll/fasync, and uses `expect_close == 42` for the classic magic-close convention.
- Event integration: registers an `ipmi_user` with callbacks for normal responses, watchdog pretimeout, and panic; also registers an `ipmi_smi_watcher` so the watchdog follows SMI interface hotplug. Reboot and panic notifiers extend or disable the timer as appropriate.
- Risks/study notes: heavy shared global state guarded by `ipmi_watchdog_mutex`; only one watchdog user/interface is supported. `module_param(pretimeout, timeout, 0644)` and `module_param(panic_wdt_timeout, timeout, 0644)` reuse the `timeout` type macro form, which is easy to misread but expands to `param_check_timeout`.
