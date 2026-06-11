# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/reloc-overflow-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/reloc-overflow-1.s`
Reproducer for ADRP/LO12 relocation overflow involving common symbols from another file. Function `dec` does `adrp var_2` plus `ldr [#:lo12:var_2]`. Integration role is half of a two-file overflow case, paired with `reloc-overflow-2.s`. Study note: generated-compiler style suggests a bug report reduction.
