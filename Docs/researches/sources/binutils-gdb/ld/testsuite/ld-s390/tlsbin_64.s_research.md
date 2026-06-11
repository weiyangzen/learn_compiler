# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin_64.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin_64.s`
Purpose: 64-bit version of `tlsbin.s`, using `.quad`, `lg`, `lgr`, `aghi`, `lmg`, and 64-bit TCB extraction. Integration role: validates the same IE-to-LE and hidden/global distinctions on s390x. Study note: compare with the 31-bit file; the logical cases are the same, only ABI mechanics differ.
