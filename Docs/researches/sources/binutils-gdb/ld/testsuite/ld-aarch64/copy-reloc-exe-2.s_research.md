# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-2.s`
Executable-side AArch64 copy-relocation stimulus combining data and text references to `global_a`..`global_d`. It uses absolute, page-relative, and PC-relative forms in `.data.rel.ro` and `main` to drive copy-reloc decisions against `copy-reloc-so.s`. Risk/study: comments encode the expected linker policy, especially that AArch64 lacks dynamic linker support for some PC-relative cases.
