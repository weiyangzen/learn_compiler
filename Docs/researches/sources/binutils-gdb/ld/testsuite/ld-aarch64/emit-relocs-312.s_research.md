# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-312.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-312.s`
Combined literal and `:got_lo12:` load relocations against common symbols `jempy/gempy/lempy`. It checks GOT low-12 load emission next to ordinary literal loads. Study note: several symbols allow local/global/common distinctions in the harness.
