# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/filters.py`
Purpose: prebuilt filter predicates for `attr.asdict`.

Important symbols/config: `_split_what` separates type objects from `Attribute` instances; `include(*what)` and `exclude(*what)` return closures checking value class membership and/or exact attribute identity.

Dependencies/integration: depends on `Attribute` from `_make` and is re-exported publicly.

Risks/study notes: filtering by class is exact `value.__class__ in cls`, not `isinstance`, so subclasses are excluded unless explicitly listed.
