# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsave.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsave.s`
64-bit XSAVE/XRSTOR family coverage for `xgetbv`, `xsetbv`, `xsave`, `xrstor`, `xsaveopt`, and explicit `64` suffixed forms, mirrored in Intel syntax. `_start` hosts many addressing permutations with low and high registers, so the test integrates with both opcode support and 64-bit addressing parser paths. Risk: it does not validate privilege/feature gating, only assembly-time acceptance.
