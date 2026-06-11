# Research: sources/binutils-gdb/gas/testsuite/gas/i386/relax.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax.s`
Mixes text and non-text sections, local jumps, string/fill padding, and a `.uleb128 .L1-.L0` across section switches; key items are `.gcc_except_table`, `.gnu.linkonce.t.blah`, and local labels `.L0`-`.L4`; role is relaxation with non-code references and linkonce sections; risk is offset computation when layout changes late.
