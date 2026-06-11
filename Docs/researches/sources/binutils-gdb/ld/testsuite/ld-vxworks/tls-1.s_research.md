# Research: sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-1.s`
VxWorks TLS metadata test. It defines TLS data object `i` in `.tls_data` and a corresponding descriptor object `__tls__i` in `.tls_vars` containing pointer, module index placeholder, and size `4`. Integration checks VxWorks TLS variable descriptor section conventions. Study note: `__tls__i` is the ABI-relevant symbol, not just `i`.
