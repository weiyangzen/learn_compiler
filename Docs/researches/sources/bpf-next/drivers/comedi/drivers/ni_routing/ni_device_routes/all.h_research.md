# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/all.h

Source group: `group-001208-4dbfac92d83a`
Grouped report: `Docs/researches/groups/group-001208-4dbfac92d83a_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/all.h`
Generated extern declaration hub for all per-board `struct ni_device_routes` objects. It centralizes symbol exposure so aggregation code can reference board definitions without per-file includes.

Dependencies are `../ni_device_routes.h` for the struct type. Integration role is build/link-time wiring: each declared symbol must be defined by some generated `.c` file and optionally referenced from `ni_device_routes_list[]`. Risk: visible mismatch with `ni_device_routes.c` implies possible stale declarations or missing registrations; declared-but-unlisted boards will compile yet remain unreachable. Study note: this file is a good completeness checklist when auditing supported board coverage.
