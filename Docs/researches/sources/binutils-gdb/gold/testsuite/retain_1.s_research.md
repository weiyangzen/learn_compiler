# Research: sources/binutils-gdb/gold/testsuite/retain_1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/retain_1.s`
- Purpose: assembler fixture mixing discardable and retained sections via section flag `R` (`SHF_GNU_RETAIN`), plus `_start`.
- Symbols/config: globals like `retain0/1/2`, locals like `lsretain*`, discarded peers `discard*`, and retained code `fnretain1`. Integration: linked then inspected by `retain.sh`. Risk/study: relies on exact section flags/order and symbol type letters from downstream tools.
