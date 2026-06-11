# Research: sources/binutils-gdb/libiberty/getopt.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/getopt.c`
- Purpose: GNU-style `getopt` with permutation, `POSIXLY_CORRECT`, optional arguments, and long-option engine support via `_getopt_internal`.
- Important symbols/configuration: public globals `optarg`, `optind`, `opterr`, `optopt`, `__getopt_initialized`; ordering modes `REQUIRE_ORDER`, `PERMUTE`, `RETURN_IN_ORDER`; helpers `exchange` and `_getopt_initialize`. `GETOPT_INTERFACE_VERSION` can elide this code on compatible glibc.
- Dependencies/integration: includes `getopt.h`; `getopt1.c` calls `_getopt_internal` for long options. Supports `_LIBC`-specific nonoption flags integration with bash.
- Risks/study notes: mutates `argv` order under `PERMUTE`, which is observable to callers. Error reporting and some branches are old libc-derived codepaths with many conditional-compilation variants; understanding `nextchar`, `first_nonopt`, and `last_nonopt` is key.
