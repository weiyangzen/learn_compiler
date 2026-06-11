# Research: sources/bpf-next/net/rfkill/rfkill.h

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/rfkill.h`
- Purpose: tiny internal header exposing rfkill core helpers to `input.c`.
- Important symbols/configuration: declarations for `rfkill_switch_all()`, EPO helpers, global state query, and input handler init/exit.
- Dependencies: shared only within `net/rfkill`.
- Integration role: keeps `input.c` decoupled from `core.c` internals while using its exported control functions.
- Risks: minimal; header guard name (`__RFKILL_INPUT_H`) reflects its narrow internal scope.
- Study notes: there is no driver-facing API here; driver APIs come from the public kernel RFKill headers, not this file.
