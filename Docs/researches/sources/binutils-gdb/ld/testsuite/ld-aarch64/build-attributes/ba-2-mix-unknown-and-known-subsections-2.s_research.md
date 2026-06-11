# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-2.s`
Companion input for mixed known/private subsections. It varies values and subsection membership (`private_3` vs `private_4`) to drive merge logic. Depends on the same build-attributes machinery. Study note: together with `-1`, it distinguishes “unknown subsection name” handling from “unknown tag in known subsection” handling.
