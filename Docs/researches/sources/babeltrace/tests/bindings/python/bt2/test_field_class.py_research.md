# Research: sources/babeltrace/tests/bindings/python/bt2/test_field_class.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_field_class.py`
- Purpose: tests field class construction and metadata APIs across all major field class families.
- Important symbols: reusable bases `_TestBase`, `_TestInt`, `_TestEnum`, `_TestDynArray`, `_TestOpt`, `_TestVar`, plus many fixtures that return field-class factory callables.
- Coverage: user attributes, bit-array length validation, integer ranges/display bases, enum mappings and lookup by value, structure members, static/dynamic array element classes and field paths, option selector/range behavior, and variant option management with and without selectors.
- Dependencies: `bt2`, `pytest`, `functools`, local `utils`, and internal `bt2.value` / `bt2.field_class`.
- Integration role: complements `test_field.py` by validating schema-level objects rather than instantiated field values, especially cross-field references expressed as field paths.
- Risks/study notes: many tests use deprecated option-construction APIs under warning filters, so this file also preserves legacy API behavior; field path assertions are structural and exact, making them sensitive to changes in how paths are represented.
