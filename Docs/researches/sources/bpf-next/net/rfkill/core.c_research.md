# Research: sources/bpf-next/net/rfkill/core.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/core.c`
- Purpose: main RFKill subsystem implementation: device registration, global state management, sysfs and miscdevice user APIs, event delivery, polling, PM hooks, and optional LED/input integration.
- Important symbols/configuration: `struct rfkill` stores per-device state bits (`RFKILL_BLOCK_HW`, `RFKILL_BLOCK_SW`, etc.), ops, work items, and sysfs device; `rfkill_global_states[]` tracks per-type global software block state; `/dev/rfkill` uses `struct rfkill_data` queues of `rfkill_event_ext`; registration path is `rfkill_alloc() -> rfkill_register()` and teardown is `rfkill_unregister()/rfkill_destroy()`.
- Dependencies: optional `CONFIG_RFKILL_LEDS` and `CONFIG_RFKILL_INPUT`; device model, miscdevice, workqueues, capability checks, and driver-provided `rfkill_ops`.
- Integration role: central control plane for all RF-killable radios. Drivers register an `rfkill` object; userspace sees sysfs plus `/dev/rfkill`; input layer can toggle global state.
- Risks: global mutex is intentionally coarse and comments note potential AB-BA deadlocks with driver locks; state transitions are split between global mutex and per-device spinlock; event fanout caps per-fd queue at `MAX_RFKILL_EVENT`; `rfkill_set_block()` may query hardware before setting software state.
- Study notes: `persistent` controls whether registration syncs from global state or preserves preinitialized software state; sysfs `soft` and `state` writes both route through `rfkill_set_block()`.
