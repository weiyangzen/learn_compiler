# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbinpic2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbinpic2.s`
Purpose: same as `tlsbinpic.s` but resolves `__tls_get_addr` through GOTPCREL-indirect calls instead of PLT calls, and uses `%r15` for large-model base. Integration role is alternate call-form coverage for TLS PIC relaxation. Risk/study note: call form differences can affect linker pattern matching.
