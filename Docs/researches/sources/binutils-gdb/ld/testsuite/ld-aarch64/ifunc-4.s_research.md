# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-4.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-4.s`
Executable-start IFUNC call test. Defines global IFUNC `foo` and multiple entry-point aliases that `bl foo`. Integration role is ensuring startup code can call an IFUNC correctly. Risk/study: multiple global start symbols help various harnesses reuse the file.
