# Research: sources/binutils-gdb/gdb/features/s390-tdb.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-tdb.xml`
Reusable S/390 tracing/debug block fragment. It declares `tdb0`, `tac`, `tct`, `atia`, and `tr0`-`tr15` as 64-bit regs in group `tdb`. Integration role is additive capability composition for TE/TEVX/GS variants. Risk is mostly semantic: names are architecture-specific and consumers must not assume generic trace-register behavior.
