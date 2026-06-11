# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_tags_inclusion.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_tags_inclusion.c`
- Purpose/role: tests MTE tag inclusion masks by repeatedly generating tagged pointers and verifying excluded/included tag behavior plus access validity.
- Key symbols/deps/risks: `verify_mte_pointer_validity()` checks in-range success and out-of-range failure; `check_single_included_tags()`, `check_multiple_included_tags()`, `check_all_included_tags()`, `check_none_included_tags()` vary inclusion masks via `mte_switch_mode()`. Risk: semantics are subtle because `MT_INCLUDE_VALID_TAG(tag)` excludes `tag`, so the test is about forbidden-tag avoidance despite some function names sounding like “included”.
