# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni-inval.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni-inval.s`
Negative test with `.arch .noavx512_vnni`, then masked XMM and ZMM `vpdpbusd` forms. Its job is to ensure disabled-feature and illegal-form rejection remains intact.
