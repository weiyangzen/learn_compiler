# Research: sources/bpf-next/include/linux/input/sh_keysc.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/sh_keysc.h`
Purpose: platform-data for SuperH KEYSC keypad controller.  
Important symbols: `SH_KEYSC_MAXKEYS` and `struct sh_keysc_info` with mode enum, scan timing, delays, and fixed keycode array.  
Dependencies/integration: consumed by KEYSC driver for hardware mode and matrix key mapping.  
Risks/study notes: keycode table size is fixed at 64 and tied to KEYIN*KEYOUT layout; incorrect mode/timing values directly affect scan hardware behavior.
