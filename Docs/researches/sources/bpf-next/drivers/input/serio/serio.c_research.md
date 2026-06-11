# Research: sources/bpf-next/drivers/input/serio/serio.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/serio.c`
- Purpose: core `serio` bus implementation. It owns port/driver registration, matching, async event handling, sysfs attributes, PM hooks, and the exported helpers (`serio_register_port`, `serio_unregister_port`, `serio_open`, `serio_interrupt`, etc.).
- Important symbols/config: global `serio_mutex` serializes subsystem-wide topology changes; `serio_list` tracks ports; `serio_event_list` plus `serio_event_work` defer register/rescan/reconnect/attach work to `system_long_wq`; `serio_bus` defines `.match/.probe/.remove/.uevent/.pm`; per-port sysfs exposes `id/*`, `modalias`, `drvctl`, `bind_mode`, `firmware_id`.
- Dependencies/integration: depends on the driver core (`device_add`, `device_attach`, `driver_register`, `device_bind_driver`), module refcounting, and callback contracts from `struct serio` / `struct serio_driver`. Child ports are created from driver `connect()` paths and are walked/destroyed as a tree.
- Risks/study notes: locking is layered (`serio_mutex`, `serio->drv_mutex`, `serio->lock`) and central to correctness; event deduplication only removes back-to-back duplicates for the same object/type; disconnect/reconnect traversals mutate child topology while walking it; `manual_bind` on either port or driver suppresses normal auto-match, so sysfs-driven binding paths matter.
