# Research: sources/bpf-next/drivers/misc/pvpanic/pvpanic.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic.c`
- Purpose: common pvpanic core managing device instances, panic/shutdown notification, and sysfs-configurable event masks.
- Important symbols: `struct pvpanic_instance`, global `pvpanic_list`/`pvpanic_lock`, `pvpanic_send_event()`, panic notifier `pvpanic_panic_nb`, sysfs attrs `capability` and `events`, exported `devm_pvpanic_probe()`.
- Dependencies: panic notifier chain, sys-off handler API, MMIO byte writes, sysfs groups, transport frontends.
- Integration role: centralizes event routing so multiple pvpanic devices can exist and all receive enabled events.
- Risks: `pvpanic_send_event()` uses `spin_trylock`; if lock contention occurs during panic/shutdown, the event is silently dropped. `events_store()` updates `pi->events` without locking, though races are likely benign. Capability is initialized by reading device register bits and masking known event flags.
- Study notes: shutdown notification is dynamically registered/unregistered via `pvpanic_synchronize_sys_off_handler()` depending on whether `PVPANIC_SHUTDOWN` is enabled.
