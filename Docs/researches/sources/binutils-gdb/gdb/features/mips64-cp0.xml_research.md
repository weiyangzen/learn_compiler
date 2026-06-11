# Research: sources/binutils-gdb/gdb/features/mips64-cp0.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-cp0.xml`
64-bit version of the MIPS CP0 subset: `status`, `badvaddr`, and `cause` widened to 64 bits. It is reused by all 64-bit MIPS target descriptions. Risk is not numbering but width: consumers must not accidentally pair this with 32-bit CPU/FPU features.
