# Research: sources/binutils-gdb/ld/testsuite/ld-xtensa/startstop.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-xtensa/startstop.s`
Purpose: Xtensa test section `TEST_SECTION` contains literals for `__start_TEST_SECTION` and `__stop_TEST_SECTION`, then `_start` loads them. Integration role is start/stop symbol synthesis test on Xtensa. Study note: literal pool usage makes the addresses materialize through relocations.
