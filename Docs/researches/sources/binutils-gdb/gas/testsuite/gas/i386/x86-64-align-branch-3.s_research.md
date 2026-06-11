# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-3.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-3.s`
Alignment test centered on calls to `__tls_get_addr` directly and via `@GOTPCREL`; role is verifying any special-case branch-alignment rules around TLS helper calls; risk is symbol-specific heuristics being over- or under-applied.
