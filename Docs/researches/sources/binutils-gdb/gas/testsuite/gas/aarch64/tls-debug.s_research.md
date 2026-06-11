# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/tls-debug.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tls-debug.s`
TLS relocation test in `.debug_info` using `%dtprel(var)` and `%dtprel(var+1)` against a `.tdata` symbol deliberately offset by 8. It checks debug-section relocation emission rather than codegen.
