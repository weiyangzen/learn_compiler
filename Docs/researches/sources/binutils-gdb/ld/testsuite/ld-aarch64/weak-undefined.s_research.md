# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-undefined.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-undefined.s`
Broad weak-undefined relocation fixture. `main` branches, calls, literal-loads, `adr`, `adrp`, and `add :lo12:` against weak undefined `foo`. Integration role is validating how many relocation kinds can legally target unresolved weak symbols. Risk/study: this is a useful survey file.
