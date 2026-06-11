# Research: sources/bpf-next/include/media/rc-map.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/rc-map.h`
Purpose: protocol-bit definitions, scancode construction macros, keymap data structures, map registration APIs, and a long list of in-kernel keymap names. `struct rc_map` and `struct rc_map_table` are the primary data contracts.  
Dependencies/integration: consumed by RC drivers and the RC core, with feature-dependent protocol bit composition via Kconfig. Risk/study note: protocol bit availability varies at build time, so “all decoder/encoder” masks are configuration-sensitive rather than absolute.
