# Research: sources/bpf-next/include/linux/input/sparse-keymap.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/sparse-keymap.h`
Purpose: generic sparse keymap support for input devices where dense matrix tables are unsuitable.  
Important symbols: `struct key_entry`, entry-type constants (`KE_KEY`, `KE_SW`, etc.), lookup helpers, setup helper, and event reporting helpers.  
Dependencies/integration: used by input drivers that receive sparse scancodes and want common key/switch mapping logic.  
Risks/study notes: drivers may extend entry types privately, so consumers of tables must know the exact contract; `KE_VSW` requires runtime value supply.
