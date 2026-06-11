# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-so.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-so.s`
Shared-object side providing object definitions `global_a`..`global_d`. These symbols are referenced by the `copy-reloc-exe*` fixtures. Integration role is to force the executable linker to choose between GOT, direct relocation, and copy relocation. Study note: values are just recognizable sentinels.
