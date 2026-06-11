# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-none-function.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-none-function.s`
Far `bl` to a symbol in distant `.foo` lacking a function type. Integration role is testing whether the linker still generates a call veneer for non-typed symbols. Risk/study: symbol type can influence stub style.
