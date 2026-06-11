# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/uao.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/uao.s`
Positive UAO test covering immediate and register forms of `msr uao` plus `mrs`. It can be gated by an external `DIRECTIVE` macro to force `.arch armv8.2-a`, showing reuse in multiple harness configurations.
