# Research: sources/bpf-next/include/linux/serio.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/serio.h`
- Purpose: core API for Linux serio ports/drivers, used by PS/2-style input transport layers.
- Important symbols: `struct serio` models a port with write/open/start callbacks, hierarchy links, driver binding state, and device core integration; `struct serio_driver` defines `interrupt`, `connect`, `reconnect`, `disconnect`, and wakeup hooks.
- Dependencies/configuration: ties into the device model (`struct device`, `struct device_driver`), locking (`spinlock_t`, `mutex`), and UAPI serio IDs from `<uapi/linux/serio.h>`.
- Integration role: bus core exposes registration helpers for ports and drivers, interrupt delivery via `serio_interrupt()`, and convenience macros like `module_serio_driver()`.
- Risks: `serio->drv` is explicitly shared with interrupt context and must be protected by both `drv_mutex` and `lock`; parent/child hierarchy implies nontrivial teardown ordering.
- Study notes: the header makes the bus layering clear: port drivers implement transport, serio drivers implement device protocol on top.
