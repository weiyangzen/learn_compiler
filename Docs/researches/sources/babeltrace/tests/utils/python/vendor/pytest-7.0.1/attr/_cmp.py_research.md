# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_cmp.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_cmp.py`
Purpose: builds lightweight wrapper classes used to customize field comparison behavior for attrs fields.

Important symbols/config: `cmp_using` synthesizes a new class with `value` slot, optional `__eq__/__ne__/__lt__/...`, same-type requirements, and optional `functools.total_ordering`. `_make_operator` wraps supplied comparator callables; `_check_same_type` enforces underlying `value` class identity.

Dependencies/integration: imports `_make_ne` from `attr._make` for consistent `__ne__`. Returned classes are intended for `attr.ib(eq=..., order=..., cmp=...)` customization.

Risks/study notes: if ordering methods are partially supplied without `eq`, it raises `ValueError`. Comparison is on wrapped `.value`, not wrapper instance identity, and type checks look at `other.value.__class__`, so wrapper misuse can produce surprising `NotImplemented`.
