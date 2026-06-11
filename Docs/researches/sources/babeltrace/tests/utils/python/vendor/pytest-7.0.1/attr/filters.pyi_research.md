# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.pyi

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.pyi`
Purpose: typing stub for `include`/`exclude` filters.

Important symbols/config: both functions accept unions of `type` and `Attribute[Any]` and return `_FilterType[Any]`.

Dependencies/integration: supports typing for `attr.asdict(..., filter=...)`.

Risks/study notes: straightforward stub; runtime exact-class semantics are not visible here.
