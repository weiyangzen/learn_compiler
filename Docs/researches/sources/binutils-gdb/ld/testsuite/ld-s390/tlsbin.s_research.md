# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbin.s`
Purpose: 31-bit executable-side TLS test that references global, local, hidden, and shared-library TLS symbols through IE and LE-style sequences. Important symbols/config: `.tbss` globals `bg*`/locals `bl*`, literal pool entries using `@indntpoff`, `:tls_load:` annotations, and TCB extraction with `ear`. Integration role: pairs with shared TLS data definitions to verify linker optimization from IE to LE when symbols are executable-local. Risk: symbol naming distinguishes executable (`bg*`,`bl*`) from shared (`sG*`,`sh*`) state; mixing them up breaks interpretation.
