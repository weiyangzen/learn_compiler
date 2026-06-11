# Research: sources/binutils-gdb/gdb/features/rs6000/power-linux.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-linux.xml`
Linux-only POWER pseudo/system registers `orig_r3` and `trap` for 32-bit targets. It integrates into Linux-flavored PowerPC descriptions such as `powerpc-32l.xml`. Risk is size sensitivity: the 64-bit Linux variant is separate, so width must track word size.
