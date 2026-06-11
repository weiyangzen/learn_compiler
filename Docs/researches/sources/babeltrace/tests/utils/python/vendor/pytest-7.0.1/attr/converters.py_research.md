# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/converters.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/converters.py`
Purpose: bundled converter helpers for attrs fields.

Important symbols/config: `optional` wraps a converter to pass through `None` and preserve optional annotations; `default_if_none` substitutes a literal default or zero-arg factory, with explicit validation around mutually exclusive/default-less cases; `to_bool` normalizes common truthy/falsy values.

Dependencies/integration: depends on `_AnnotationExtractor` for propagated annotations and `Factory`/`NOTHING`/`pipe` from attrs internals. Publicly re-exported from `attr.__init__`.

Risks/study notes: `default_if_none` forbids `Factory(..., takes_self=True)` because converter context lacks `self`. `to_bool` uses set membership, so non-hashable inputs fall through to `ValueError`.
