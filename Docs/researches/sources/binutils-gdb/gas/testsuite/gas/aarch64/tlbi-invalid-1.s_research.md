# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbi-invalid-1.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbi-invalid-1.s`
Negative TLBI alias test covering illegal extra operands on no-`Xt` forms across base and `+xs` architectures, plus version-specific invalidities. The main risk is alias tables incorrectly inheriting optional `Xt` acceptance.
