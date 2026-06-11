# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/sh2.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh2.c`
Secondary shared-library source defining `shlibvar2`, `visibility_com`, `shlib_shlibcalled`, and optionally visibility-related symbols/functions when `DSO_DEFINE_TEST` or `HIDDEN_WEAK_TEST` is enabled. It also provides non-shared fallbacks for `overriddenvar`, `shlib_overriddencall2`, and `shared_data`. Integration is to supply alternate definitions that should or should not satisfy non-default-visibility references from `sh1.c`. Study note: this file is mainly about which definitions must not interpose across visibility boundaries.
