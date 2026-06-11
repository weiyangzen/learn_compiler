# Research: sources/bpf-next/lib/kunit/device-impl.h

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/device-impl.h`
- Purpose: internal declarations for bringing up and tearing down the KUnit fake bus.
- Important symbols/config: `kunit_bus_init()` and `kunit_bus_shutdown()`.
- Dependencies: paired with `device.c`.
- Integration role: keeps the bus lifecycle private to KUnit internals while exposing it across implementation units.
- Risks: header comments explicitly mark it internal-only.
- Study notes: very small, but it defines the boundary between public device helpers and bus plumbing.
