# Research: sources/bpf-next/include/net/Space.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/Space.h`
- Purpose: legacy probe declarations for old Ethernet drivers, intended to standardize `ethX` naming.
- Important symbols: only `ne_probe()` and `cs89x0_probe()`.
- Integration role: historical probe entry points, likely used by old platform/network setup code.
- Risks: extremely sparse and clearly legacy; any modern code depending on this would be suspect.
- Study notes: this header is a compatibility artifact more than an active subsystem API.
