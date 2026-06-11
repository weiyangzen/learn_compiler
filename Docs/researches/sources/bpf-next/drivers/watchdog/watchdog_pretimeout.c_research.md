# Research: sources/bpf-next/drivers/watchdog/watchdog_pretimeout.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_pretimeout.c`
- Purpose: manages pretimeout governors and the set of watchdog devices that can emit pretimeout events.
- Important symbols/config: global `default_gov`, `pretimeout_lock` for device/governor pointer changes, `governor_lock` for governor list serialization, `watchdog_register_governor()/unregister_governor()`, `watchdog_register_pretimeout()/unregister_pretimeout()`, sysfs helpers for governor enumeration/get/set.
- Dependencies/integration: tied to `watchdog_pretimeout.h` ABI and `watchdog_device->gov`; sysfs-facing functions are called from `watchdog_dev.c`; governor callbacks run inside `watchdog_notify_pretimeout()`.
- Risks: governor callback executes while `pretimeout_lock` is held, so governor implementations must be careful about sleeping or reentry; default-governor replacement updates all registered devices under spinlock; list/object lifetime relies on strict unregister ordering.
- Study notes: the split locking model is deliberate: mutex for external registration/user operations, spinlock for fast-path pointer/state updates. Default governor matching is string-based against `WATCHDOG_PRETIMEOUT_DEFAULT_GOV`.
