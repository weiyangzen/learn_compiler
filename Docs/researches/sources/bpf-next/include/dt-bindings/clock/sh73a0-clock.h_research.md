# Research: sources/bpf-next/include/dt-bindings/clock/sh73a0-clock.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sh73a0-clock.h`
Renesas SH73A0 binding maps CPG clocks and MSTP gate bits into named IDs. The values within `MSTP0..5` sections are register bit positions rather than one contiguous global clock sequence, so consumers and maintainers need to read them as bank-local hardware indices.
