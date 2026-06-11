# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hilo.s`
Focused MIPS64r6 `%pcrel_hi/%pcrel_lo` test around range boundaries and very large code separation created by `.rept 49152`. It exercises both direct `addiu` pairing and the pattern where `%pcrel_lo` is first materialized into a temporary and then added to `auipc`; boundary cases like `0x7ff8/0x800c` and `0xfff0/0x10010` are the core study points.
