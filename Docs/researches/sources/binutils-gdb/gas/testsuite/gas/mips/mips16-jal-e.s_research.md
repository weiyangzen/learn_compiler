# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jal-e.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jal-e.s`
Minimal MIPS16e call-encoding test using `jalx.e` and `jal.e`. It depends only on unresolved labels `bar`/`baz` and padding directives used to stabilize `objdump` output; the risk area is assembler selection of the `.e` extended encodings rather than plain `jal` forms.
