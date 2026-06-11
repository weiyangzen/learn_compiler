# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-3.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-3.s`
Branch-alignment test built around `call ___tls_get_addr` and `call *___tls_get_addr@GOT(%ecx)`. Important dependency is the GOT-form symbol reference; the visible risk is special handling of PLT/TLS-related calls changing padding or relaxation behavior.
