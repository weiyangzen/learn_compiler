# Research: sources/babeltrace/src/bindings/python/bt2/bt2/object.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/object.py`
- Purpose: foundational Python ownership model for wrapped native objects.
- Important symbols: `_BaseObject` stores `_ptr_internal`; `_SharedObject` owns a native ref and releases it in `__del__`; `_UniqueObject` does not own the native object directly but holds a ref on its owner instead.
- Dependencies/integration: nearly every Python wrapper subclasses one of these. `_create_from_ptr()` steals an existing reference, while `_create_from_ptr_and_get_ref()` acquires a new one.
- Risks/study notes: `__del__`-based lifetime control makes cycles important; the code assumes `_ptr_internal` is always initialized, hence the defensive `__new__()` path.
