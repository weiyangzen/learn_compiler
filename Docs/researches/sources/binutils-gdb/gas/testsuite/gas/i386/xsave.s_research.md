# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xsave.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xsave.s`
32-bit XSAVE/XRSTOR baseline test with AT&T and Intel syntax, plus `.arch` blocks for `avx`, `lwp`, `mpx`, and `ospke` to confirm these feature selections still admit `xsave/xrstor`. Label `_start` covers basic instructions; sublabels `avx`, `lwp`, `mpx`, and `pku` make architecture gating the important configuration. Risk: feature-default changes may affect these architecture-scoped acceptance expectations.
