# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/align-branch-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/align-branch-1.s`
x86-64 TLS/local branch-alignment test. `_start` includes a branchy sequence plus `bar@tlsld(%rip)` / `__tls_get_addr@PLT` / `bar@dtpoff(%rax)` accesses, then defines TLS variable `bar` in `.tdata`. Integration mixes TLS LD model relocations with short branches, likely to test alignment-sensitive relaxation. Risk/study: branch placement around TLS call sequences can affect linker padding or relaxation.
