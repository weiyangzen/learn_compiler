# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/raw.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/raw.s`
Purpose: alias/raw-instruction equivalence coverage. Symbols/config: aliases like `xxmr`, `xxlnot`, `xvmovsp`, `vmr`, `mr`, `not`, `crnot/crclr/crset`, `li/lis`, branch aliases, `nop/xnop`, TAR/cache aliases, `pli/pla`. Integration role: ensures gas accepts friendly spellings and maps them to the right canonical encodings. Risks/study: best read as an alias dictionary.
