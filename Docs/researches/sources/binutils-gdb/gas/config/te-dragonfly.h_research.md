# Research: sources/binutils-gdb/gas/config/te-dragonfly.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-dragonfly.h`
DragonFlyBSD environment header: `TE_DragonFly`, dollar/fb local labels, and `obj-format.h`. The comment explains the real purpose: elsewhere, `TE_DragonFly` suppresses `/` as a comment character to avoid conflicts with kernel code using division syntax. Risk is lexical rather than binary.
