# Research: sources/bpf-next/lib/tests/cmdline_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/cmdline_kunit.c`
- Purpose: KUnit tests for command-line parsing helpers from `cmdline.c`, mainly `get_option()` and `get_options()`.
- Important symbols/config: malformed token tables `cmdline_test_strings`/`cmdline_test_values` and range-expansion tables `cmdline_test_range_strings`/`cmdline_test_range_values` fully drive expected behavior.
- Dependencies: KUnit, kernel string/random helpers, and the parsing APIs from core kernel headers.
- Integration role: validates pointer advancement, integer presence/absence handling, and range list expansion/validation behavior.
- Risks: some tests inject random numeric prefixes/suffixes via `get_random_u8()`, so the exact string changes per run even though the expected parse shape does not; malformed-input handling is hard-coded to current parser semantics.
- Study notes: `cmdline_do_one_test()` and `cmdline_do_one_range_test()` are the only real logic; the rest is input matrix coverage.
