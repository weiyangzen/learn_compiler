# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin.td

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin.td`
Purpose: DejaGnu-style test descriptor for the 31-bit `tlsbin` case. It compiles `tlsbinpic.s` and `tlsbin.s`, links `-shared -melf_s390`, dumps `.tdata`, and regex-matches expected TLS initialization words. Integration role: encodes the expected final image content rather than code execution. Risk: regexes are layout-sensitive but intentionally tolerant on addresses.
