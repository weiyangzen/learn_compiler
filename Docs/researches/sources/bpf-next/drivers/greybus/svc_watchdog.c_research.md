# Research: sources/bpf-next/drivers/greybus/svc_watchdog.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/svc_watchdog.c`
- Purpose: optional watchdog around the SVC connection that periodically pings and reacts to failures.
- Important symbols/config: `struct gb_svc_watchdog`; `SVC_WATCHDOG_PERIOD`; `gb_svc_watchdog_create()/destroy()/enable()/disable()`; actions `GB_SVC_WATCHDOG_BITE_PANIC_KERNEL` and `GB_SVC_WATCHDOG_BITE_RESET_UNIPRO`.
- Dependencies: delayed work, PM notifier, `gb_svc_ping()`, `call_usermodehelper()`.
- Integration role: attached after SVC hello to monitor controller health and optionally trigger recovery.
- Risks: reset path is Android-specific (`/system/bin/start unipro_reset`); `reset_work` is a single file-scope static delayed work, so it is not naturally per-SVC; on reset action the watchdog disables itself after scheduling recovery, so it will not retry unless re-enabled.
- Study notes: suspend integration is minimal but sensible: disable before suspend, re-enable after resume via PM notifier callbacks.
