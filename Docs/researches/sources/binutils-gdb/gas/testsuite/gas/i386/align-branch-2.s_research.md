# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-2.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-2.s`
Similar alignment stress case, but focused on indirect `jmp *%eax`, indirect `call *%eax`, direct `call foo`, and memory-indirect `call *foo`. Integration role is making sure branch/call alignment logic treats different transfer types correctly.
