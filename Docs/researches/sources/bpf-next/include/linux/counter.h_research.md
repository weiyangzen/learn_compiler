# Research: sources/bpf-next/include/linux/counter.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/counter.h`
Purpose: full kernel counter subsystem API for describing counter devices, signals, counts, synapses, extensible components, events, and character-device/event delivery.

- Important symbols: `struct counter_device`, `counter_ops`, topology structs (`counter_signal`, `counter_synapse`, `counter_count`), component abstraction `struct counter_comp` and `enum counter_comp_type`, event structures, lifecycle APIs (`counter_alloc`, `counter_add`, `counter_unregister`, devm variants), event push helper, and a large family of component-definition macros (`COUNTER_COMP_*`, `DEFINE_COUNTER_*`).
- Dependencies: device model, cdev, kfifo, locking/waitqueue primitives, and UAPI counter definitions.
- Integration role: hardware counter drivers instantiate these structs/macros to declare sysfs-visible capabilities and runtime event streams through a common subsystem.
- Risks: `struct counter_comp` uses unions of many callback signatures keyed by `type`; mismatching type and callback family is easy. Event-list and FIFO handling involves several locks with different scopes.
- Study notes: the macro layer is substantial and intended to reduce boilerplate. The model distinguishes device-level, count-level, signal-level, and array-valued components, which is the key conceptual structure.
