# Research: sources/binutils-gdb/gdb/features/mips-cp0.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-cp0.xml`
Declares the MIPS CP0 subset exposed to GDB: `status`, `badvaddr`, and `cause` with fixed register numbers. It integrates as an included control-register feature in both generic and Linux target descriptions. Study note: the sparse numbering (`32`, `35`, `36`) is intentional and matches legacy register layouts.
