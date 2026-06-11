# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin_64.td

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin_64.td`
Purpose: test descriptor for the 64-bit `tlsbin` scenario. It assembles `tlsbinpic_64.s` and `tlsbin_64.s`, links `-shared -melf64_s390`, and checks `.tdata` contents. Integration role: expected-data harness for s390x TLS linker behavior. Risk: same as the 31-bit `.td` file.
