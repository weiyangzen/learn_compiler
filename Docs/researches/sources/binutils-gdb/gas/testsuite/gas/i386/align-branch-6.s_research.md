# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-6.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-6.s`
Very small but tricky input: `.nops 62`, raw `.byte 0xf2`, then `jnc .L0`. It looks aimed at prefix-byte adjacency and branch-boundary calculations; study note is that the naked `0xf2` matters more than the branch itself.
