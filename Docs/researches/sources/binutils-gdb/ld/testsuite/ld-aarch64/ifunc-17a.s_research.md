# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17a.s`
Main/executable side of a weak IFUNC-vs-common-symbol test. It defines multiple start symbols and a common object `foo`. Integration role is checking how a weak IFUNC definition in another object interacts with a common symbol. Study note: entry-point aliases keep the object linkable under varied startup expectations.
