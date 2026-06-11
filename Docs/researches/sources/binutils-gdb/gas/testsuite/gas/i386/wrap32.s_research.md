# Research: sources/binutils-gdb/gas/testsuite/gas/i386/wrap32.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/wrap32.s`
Checks constant folding and 32-bit wraparound with immediates, memory immediates, arithmetic on `val`/`sym`, and `.long/.slong` data near wrap boundaries; role is expression evaluation and truncation/sign rules; risk is inconsistent folding between code and data paths.
