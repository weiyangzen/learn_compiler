# Research: sources/bpf-next/lib/kunit/assert.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/assert.c`
- Purpose: formatting/serialization of KUnit assertion failures into `string_stream`s.
- Important symbols/config: `kunit_assert_prologue`, `kunit_assert_print_msg`, `kunit_*_assert_format` variants for unary, pointer, binary integer/pointer/string, memory, and `kunit_assert_hexdump`; `VISIBLE_IF_KUNIT` exposes helpers to tests.
- Dependencies: KUnit assertion structs, string-stream API, slab/string helpers.
- Integration role: converts structured assertion metadata into human-readable KTAP/log output.
- Risks: literal-detection helpers (`is_literal`, `is_str_literal`) affect whether value lines are suppressed, so formatting tests depend on these exact heuristics.
- Study notes: hexdump marks differing bytes as `<xx>` and is reused by memory assertion formatting.
