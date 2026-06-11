# Research: sources/binutils-gdb/ld/testsuite/ld-spu/ovl2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/ovl2.s`
Second SPU overlay test with `setjmp`/`longjmp`, embedded word tables referencing labels across overlay sections, and explicit `_SPUEAR_f1_a2`/`_SPUEAR_version` symbols. Purpose is to validate overlay metadata, non-alloc references, and special exported overlay entry symbols. Integration is more metadata-heavy than `ovl.s`. Risk/study: the nonalloc section and explicit version symbol suggest loader-format coordination beyond plain relocation.
