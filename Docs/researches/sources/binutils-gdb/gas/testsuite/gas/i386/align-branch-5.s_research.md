# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-5.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-5.s`
Loop-oriented alignment test using `.p2align 4,,15`, backward `jne`, `rep stosl`, and `call bar`. The third alignment argument caps skipped bytes, so the file is really about thresholded loop/header alignment behavior; risk is policy drift in max-skip handling.
