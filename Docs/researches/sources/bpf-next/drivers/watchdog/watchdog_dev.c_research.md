# Research: sources/bpf-next/drivers/watchdog/watchdog_dev.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_dev.c`
- Purpose: generic watchdog core character-device layer for `/dev/watchdog` and `/dev/watchdogN`; owns open/close/ioctl/write semantics, sysfs exposure, worker-driven keepalive scheduling, suspend/resume hooks, and legacy minor handling.
- Important symbols/config: `watchdog_core_data` lifecycle via `watchdog_cdev_register()/unregister()`, timing helpers (`watchdog_need_worker()`, `watchdog_next_keepalive()`, `__watchdog_ping()`), file ops (`watchdog_open()/release()/ioctl()/write()`), module params `handle_boot_enabled` and `open_timeout`, sysfs attrs under `CONFIG_WATCHDOG_SYSFS`, pretimeout calls via `watchdog_hrtimer_pretimeout_*()`.
- Dependencies/integration: depends on `watchdog_core.h` types/bit flags, per-driver `watchdog_device` ops, `watchdog_pretimeout.*`, `hrtimer`, `kthread_worker`, miscdevice for legacy `/dev/watchdog`, tracepoints in `trace/events/watchdog.h`. Drivers register through `watchdog_dev_register()`, then this file mediates userspace ABI and fallback kernel keepalive.
- Risks: mixed state between `WDOG_ACTIVE`, `WDOG_HW_RUNNING`, `_WDOG_DEV_OPEN`, and magic-close bits is subtle; incorrect driver ops can break module refcounting or worker scheduling; `watchdog_hrtimer_pretimeout_start()` is invoked from several paths so timeout/pretimeout invariants matter; open-deadline behavior changes when hardware is already running.
- Study notes: follow the lock discipline comment blocks closely; read `watchdog_start/stop/ping` together with `watchdog_update_worker`; legacy id `0` gets both miscdevice and cdev paths; suspend/resume deliberately pings once and then cancels queued work.
