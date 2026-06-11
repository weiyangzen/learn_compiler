# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel.s`
Broad PC-relative relocation fixture. It covers `adrp`, `adr`, literal `ldr`, `PREL16/32/64`, and contrasts global `global_a` with hidden `global_b`. Integration role is verifying that hidden definitions bind locally while ordinary globals may still require copy-reloc-aware treatment. Study note: the comment explicitly states the intended semantic distinction.
