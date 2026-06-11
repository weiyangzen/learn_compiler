# Research: sources/binutils-gdb/ld/testsuite/ld-alpha/tlslib.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlslib.s`
Alpha shared-library TLS data provider plus dummy `__tls_get_addr`. It defines global TLS symbols `sG1..sG8` in `.tdata`. Integration role is the library side for TLS PIC/executable tests. Study note: stub `__tls_get_addr` keeps tests self-contained.
