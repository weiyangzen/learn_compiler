# Research: sources/bpf-next/tools/perf/tests/api-io.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/api-io.c`
- Purpose: unit tests for low-level buffered I/O helpers in `api/io.h`, covering character, hex, decimal, and line parsing.
- Important symbols/config: `make_test_file()`, `setup_test()`, `cleanup_test()`, and `EXPECT_EQUAL`/`EXPECT_EQUAL64`; tests exercise `io__get_char`, `io__get_hex`, `io__get_dec`, and `io__getline`.
- Dependencies/integration: uses temporary files under `/tmp`, `io__init()`, and the perf test harness via `DEFINE_SUITE`.
- Risks/study notes: asserts hard-code parser return conventions like `-1` for EOF and `-2` for parse failure, so this doubles as ABI documentation for the I/O helpers.
