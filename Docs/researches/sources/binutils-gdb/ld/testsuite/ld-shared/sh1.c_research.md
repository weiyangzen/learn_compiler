# Research: sources/binutils-gdb/ld/testsuite/ld-shared/sh1.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-shared/sh1.c`
Primary shared-library implementation file. It defines/uses exported vars (`overriddenvar`, `shlibvar1`, external `mainvar`, `shlibvar2`), cross-DSO calls (`main_called`, `shlib_overriddencall2`, `shlib_shlibcalled`), function-pointer roundtrips, and a local-data sanity function `shlib_check`. Integration role is exposing shared-library references that should resolve to main or peer-DSO definitions depending on symbol semantics. Risk/study: the file deliberately mixes data interposition, function interposition, and internal shared-library calls in one surface.
