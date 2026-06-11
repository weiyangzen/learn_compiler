# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlslib.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlslib.s`
Purpose: support shared TLS library for 31-bit tests, defining `sG1..sG8` in `.tdata` and a dummy `__tls_get_offset`. Integration role: supplies externally defined TLS variables and resolver symbol for GD/LD sequences. Risk: none beyond matching the naming assumptions in the test clients.
