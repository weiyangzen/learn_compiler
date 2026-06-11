# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/local.mk

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/local.mk`
- Automake fragment registering decode-side test programs.
- `check_PROGRAMS` is conditional on `HAVE_COMPAT_DEJAGNU`, matching configure-time gating.
- Each test program inherits shared `$(testsuite_LDADD)` and `$(testsuite_CPPFLAGS)`, linking against built `libsframe.la`.
- Integration role: compile-time wiring between test sources and the common testsuite framework.
- Risks/study notes: only listed tests build here; missing sources are simply absent from coverage unless included elsewhere.
