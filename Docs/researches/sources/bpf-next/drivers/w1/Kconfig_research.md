# Research: sources/bpf-next/drivers/w1/Kconfig

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/Kconfig`
Purpose: top-level Kconfig entry for Dallas 1-wire support.

Important symbols/configuration: `menuconfig W1` controls the subsystem and builds module `wire`; `W1_CON` optionally enables connector-based userspace communication and defaults to `y` when `CONNECTOR` is available; it includes `masters/Kconfig` and `slaves/Kconfig`.

Dependencies: `HAS_IOMEM` for the subsystem, `CONNECTOR` for netlink/connector-style userspace messaging.

Integration role: build-time entry point for the whole W1 stack and its master/slave drivers.

Risks: enabling `W1_CON` exposes command/event plumbing to userspace; the help text documents three message classes, which implies kernel/userspace API expectations outside this snippet.

Study notes: this file is configuration glue, not runtime logic; useful for understanding which master drivers below are selectable.
