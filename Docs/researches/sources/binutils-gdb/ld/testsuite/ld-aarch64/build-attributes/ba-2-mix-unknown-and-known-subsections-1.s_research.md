# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-1.s`
Fixture mixing known subsections with private/unknown subsection names (`private_*`). It combines integer and string forms across known and unknown names. Integration role is testing linker handling of custom subsections alongside standardized ones. Risk is that behavior for private subsection names is implementation-defined and easy to regress.
