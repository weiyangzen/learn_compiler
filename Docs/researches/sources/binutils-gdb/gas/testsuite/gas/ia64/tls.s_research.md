# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/tls.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/tls.s`
Purpose: positive IA-64 TLS model coverage defining `.tdata` objects and a `foo` procedure that uses local-exec, initial-exec, and dynamic TLS access sequences. Dependencies/integration: key relocations are `@tprel`, `@dtprel`, `@dtpmod`, and `@ltoff(...)`; runtime integration assumes `gp`, `r13`, and `__tls_get_addr`. Risks/study notes: `gp` save/restore around calls is deliberate; this file is valuable for studying real ABI-style TLS codegen patterns.
