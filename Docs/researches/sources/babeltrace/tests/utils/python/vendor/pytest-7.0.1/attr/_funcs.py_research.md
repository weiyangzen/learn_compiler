# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_funcs.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_funcs.py`
Purpose: runtime helper functions for introspection, serialization, copying/evolution, and type resolution on attrs classes.

Important symbols/config: `asdict`, `_asdict_anything`, `astuple`, `has`, `assoc`, `evolve`, and `resolve_types`. Serialization supports recursion, filtering, collection-type retention, and value serializers; `evolve` reconstructs via init aliases; `resolve_types` uses `typing.get_type_hints` and mutates frozen `Attribute.type` via `_obj_setattr`.

Dependencies/integration: depends on `_make`’s `fields`, `NOTHING`, `_obj_setattr`, and exception classes. Public API surface is re-exported from `attr.__init__` and mirrored in `_next_gen`.

Risks/study notes: `assoc` is deprecated and shallow-copies, unlike `evolve` which calls the constructor. Recursive serialization handles attrs instances nested inside collections/dicts, but `value_serializer` is invoked in different contexts (`inst, field, value` vs `None, None, value`) that callers must tolerate.
