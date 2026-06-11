# Research: sources/elfutils/tests/Makefile.am

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/Makefile.am`
- Purpose: automake manifest for the elfutils test suite, defining test binaries, shell-script tests, runtime environment, conditional feature gates, and link dependencies.
- Important configuration: `check_PROGRAMS` and `TESTS` are the authoritative inventories; `TESTS_RPATH`, `BIARCH`, `DEBUGINFOD`, `LZMA`, `HAVE_ZSTD`, sanitizers, and `GCOV` gate large chunks of behavior; `TESTS_ENVIRONMENT`/`installed_TESTS_ENVIRONMENT` export paths, locale, valgrind settings, and tool overrides.
- Dependencies: ties tests to in-tree `libelf`, `libdw`, `libasm`, `libebl`, `libeu`; special-case link lines exist for threaded tests, biarch child builds, and `system-elf-*` header-compatibility checks.
- Integration role: this file is the build/test topology for the entire subset. It decides which binaries exist, how they link, which scripts run, and which fixture archives/binaries are distributed in `EXTRA_DIST`.
- Risks: broad conditional logic means coverage differs sharply by platform and configure flags; RPATH/static-vs-shared linking can hide integration issues; the huge `EXTRA_DIST` list is brittle and easy to desynchronize from scripts.
- Study notes: for any test source here, check its `*_LDADD`, whether it is in `TESTS`, and whether scripts rather than binaries carry the real assertions.
