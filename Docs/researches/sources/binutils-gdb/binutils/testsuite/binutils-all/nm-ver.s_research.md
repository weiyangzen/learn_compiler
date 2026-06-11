# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/nm-ver.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/nm-ver.s`
Purpose: versioned-symbol fixture. Key symbols/config: `.symver foo_old,foo@VER_1`, hidden alias `foo_old`, `.symver foo_new,foo@@VER_2` for default version, both with one-byte bodies. Integration: tests `nm`/readelf symbol-version display and hidden alias treatment. Risks/study: versioning and visibility interact; `foo_old` is both globally named and hidden.
