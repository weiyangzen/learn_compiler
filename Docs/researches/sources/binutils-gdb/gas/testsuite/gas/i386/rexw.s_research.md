# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rexw.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rexw.s`
Confirms cases where `REX.W` should be ignored on SSE/AVX extract/insert/movmsk/pmovmskb-style instructions in both syntaxes; `foo` is the anchor; integration role is preventing unwanted width promotion when a 64-bit destination register appears; risk is accidental reinterpretation of ignored `W` as semantic.
