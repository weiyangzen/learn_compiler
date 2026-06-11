# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe.s`
Simplest executable-side copy-reloc input using four `movz/movk` absolute relocations against `global_a`. It depends on a DSO definition from `copy-reloc-so.s`. Integration role is baseline copy-relocation generation for text references. Risk/study: instruction sequence intentionally spans `abs_g0..g3`.
