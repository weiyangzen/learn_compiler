# Research: sources/bpf-next/drivers/base/container.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

## `sources/bpf-next/drivers/base/container.c`

- Purpose: defines the built-in `container` system bus/subsystem and registers it under `/sys/devices/system/container`.
- Important symbols:
  - `container_subsys`: a `struct bus_type` with `.name`/`.dev_name` set to `"container"` and minimal `.online`/`.offline` support.
  - `container_offline()`: delegates to `struct container_dev`’s optional `offline` callback.
  - `container_dev_init()`: init-time registration via `subsys_system_register()`.
- Dependencies/configuration: depends on `linux/container.h`, `base.h`, and the subsystem registration path implemented in `bus.c`.
- Integration role: concrete example of a “system subsystem” using the generic bus/subsystem machinery from `bus.c`; it plugs into device hotplug online/offline handling from `core.c`.
- Risks:
  - Very thin wrapper: almost all semantics are delegated to the container device implementation. If `offline` callbacks are missing or inconsistent, the subsystem adds little protection.
  - Since `.online` is trivially successful, any state restoration policy must live elsewhere.
- Study notes: useful as a minimal specimen for how a subsystem-style `bus_type` is declared and registered without bespoke bus logic.
