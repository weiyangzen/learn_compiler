# Research: sources/bpf-next/lib/kunit/assert_test.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/assert_test.c`
- Purpose: KUnit self-tests for assertion-formatting helpers and literal-detection utilities.
- Important symbols/config: tests cover `is_literal`, `is_str_literal`, prologue/message formatting, all formatter variants, and hexdump behavior; `KUNIT_DEFINE_ACTION_WRAPPER(kfree_wrapper, ...)` cleans up string-stream output.
- Dependencies: KUnit test macros, internal `string-stream` API, exported helpers from `assert.c`.
- Integration role: regression coverage for textual failure output, not just logical pass/fail behavior.
- Risks: tests check substring presence rather than full exact strings in many cases, so they tolerate some formatting shifts but not semantic omissions.
- Study notes: helper `get_str_from_stream()` converts a fragmented stream into one allocated string and defers cleanup through KUnit actions.
