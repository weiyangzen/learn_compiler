# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-312.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-312.s`
GC test for GOT low-12 load relocation `ldr x3, [x2, #:got_lo12:sym312_notused]`. It complements the prior GOT-page fixture. Risk/study: linker must keep or discard supporting GOT entries consistently with section liveness.
