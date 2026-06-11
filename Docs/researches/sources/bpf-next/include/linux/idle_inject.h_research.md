# Research: sources/bpf-next/include/linux/idle_inject.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/idle_inject.h`
- Purpose: public API for registering and controlling CPU idle-injection devices.
- Important symbols/config: opaque `struct idle_inject_device`; register/unregister/start/stop calls; duration getters/setters; latency setter; optional `update()` callback via `idle_inject_register_full()`.
- Dependencies: `struct cpumask` and a boolean callback, but the header keeps implementation details private.
- Integration role: used by thermal/power-management style code that needs to force periodic idle residency on a CPU set.
- Risks: lifecycle ordering matters (`register` before `start`, `stop`/`unregister` cleanup); semantics of `update()` are not visible here, so consumers must follow implementation-side expectations.
- Study notes: this is an opaque control API; the most important thing to inspect next is how run/idle durations interact with latency constraints in the implementation.
