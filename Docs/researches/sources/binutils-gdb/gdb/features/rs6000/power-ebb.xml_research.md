# Research: sources/binutils-gdb/gdb/features/rs6000/power-ebb.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-ebb.xml`
Three-register feature for POWER8 Event-Based Branching state: `bescr`, `ebbhr`, `ebbrr`. All are marked `save-restore="no"`, signaling debugger/remote protocol consumers that these are not ordinary callee-save/restore registers. Study note: that attribute is the key semantic content here.
