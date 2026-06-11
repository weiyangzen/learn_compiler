# Research: sources/babeltrace/tests/utils/python/tjson.py

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/python/tjson.py`
Typed JSON wrapper layer that preserves path information for better assertion errors. Important symbols are `Path`, `Val` subclasses (`NullVal`, `BoolVal`, `IntVal`, `FloatVal`, `StrVal`, `ArrayVal`, `ObjVal`), `wrap`, `loads`, and `load`; dependencies are standard `json`, `re`, and `typing` generics. Integration role is test-side JSON inspection with jq-like path strings; risks are deliberate strictness (`TypeError` on mismatches), no slice support for arrays, and only raw JSON types are supported.
