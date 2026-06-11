# Research: sources/binutils-gdb/gdb/features/rs6000/power-dscr.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-dscr.xml`
Single-register feature for the 64-bit POWER Data Stream Control Register `dscr`. It is an optional architectural add-on, likely enabled only on newer POWER generations. Risk is low; the main note is that it cleanly isolates one SPR instead of folding it into large monolithic core descriptions.
