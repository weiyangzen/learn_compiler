# Research: sources/bpf-next/arch/parisc/include/asm/pdc.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/pdc.h`
Primary firmware interface header: global firmware mode/state, a large set of PDC call wrappers, firmware-width helpers, console I/O, reset/power hooks, rendezvous helpers, and PAT/legacy mode indicators. It integrates across boot, console, topology, time, cache, and error handling; firmware call conventions and width switching are the critical study areas.
