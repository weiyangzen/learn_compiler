# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-tls-pie.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-tls-pie.c`
Same crash structure as `gcore-relro-pie.c`, but adds TLS variables `__thread long j; __thread char i;` sized to provoke TLS header padding differences. Integration role is testing PIE core dumping with TLS layout changes; risk is the intentional crash and linker-specific padding assumptions noted in comments.
