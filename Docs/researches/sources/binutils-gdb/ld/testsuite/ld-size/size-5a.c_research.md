# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-5a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-5a.c`
TLS version of the multi-accessor size driver. It expects size values plus successful writes to `bar[2]` and `foo[3]`. Integration depends on TLS-aware accessors in the companion file. Study note: checking both `.tbss`-like zero-init and `.tdata`-like initialized TLS coverage in one test is the point.
