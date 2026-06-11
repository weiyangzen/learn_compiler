# Research: sources/bpf-next/lib/tests/glob_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/glob_kunit.c`
- Purpose: parameterized KUnit tests for `glob_match()`.
- Important symbols/config: `glob_test_case` covers literals, empty strings, character classes, negated classes, range syntax corner cases, `?`, `*`, and multi-asterisk backtracking. `KUNIT_ARRAY_PARAM(glob, ...)` generates readable case descriptions.
- Dependencies: `<linux/glob.h>`, KUnit.
- Integration role: acts as a compact behavioral spec for the kernel glob matcher’s accepted pattern syntax and matching semantics.
- Risks: coverage is ASCII-centric and focused on parser/matcher logic, not performance or pathological backtracking cost.
- Study notes: the “corner cases in character class parsing” block is the highest-value part if you need the matcher’s exact grammar.
