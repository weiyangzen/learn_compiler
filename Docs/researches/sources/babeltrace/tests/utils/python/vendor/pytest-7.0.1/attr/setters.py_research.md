# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/setters.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/setters.py`
Purpose: built-in `on_setattr` hooks for attrs classes.

Important symbols/config: `pipe` composes setter hooks; `frozen` always raises `FrozenAttributeError`; `validate` reruns per-attribute validators unless globally disabled; `convert` reruns converters; `NO_OP` disables inherited/class-wide hooks for specific fields.

Dependencies/integration: consumed heavily by `_make.py` and `_next_gen.py` when generating `__setattr__` and choosing defaults like `_ng_default_on_setattr`.

Risks/study notes: hooks run on normal attribute assignment after initialization, so mutable attrs classes can enforce conversions/validation at mutation time. Since this is driven by generated `__setattr__`, custom user `__setattr__` is incompatible with attrs hooks.
