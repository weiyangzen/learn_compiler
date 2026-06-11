# Research: sources/bpf-next/security/ipe/policy_tests.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy_tests.c`
- Purpose: KUnit coverage for IPE parser acceptance/rejection behavior.
- Important symbols: `policy_case` table with valid/invalid examples; parameterized `ipe_parser_unsigned_test()`; `ipe_parser_widestring_test()`; suite registration `kunit_test_suite(ipe_parser_test_suite)`.
- Dependencies/config: KUnit, `ipe_new_policy()`, and parser-related structures.
- Integration role: regression net for grammar edge cases such as comments, whitespace, bad versions, ordering errors, double defaults, invalid digest syntax, embedded NUL truncation, and wide-string rejection.
- Risks/study notes: tests are mostly error-handling oriented rather than semantic matching correctness; they document accepted policy language better than comments do.
