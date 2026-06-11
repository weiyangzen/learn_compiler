# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.encode/local.mk

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.encode/local.mk`
- Automake fragment for encoder-side tests.
- Builds only `encode-1`, again behind `HAVE_COMPAT_DEJAGNU`.
- Reuses shared test link/include variables from parent `local.mk`.
- Integration role: minimal but sufficient registration for encode regression coverage.
- Risks/study notes: single-test coverage means encoder edge cases live mostly in find/decode tests rather than dedicated encode tests.
