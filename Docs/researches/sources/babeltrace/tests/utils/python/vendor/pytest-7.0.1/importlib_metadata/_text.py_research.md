# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/importlib_metadata/_text.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/importlib_metadata/_text.py`
- Purpose/integration: case-insensitive string implementation used for metadata keys.
- Key points: `FoldedCase` overrides equality, ordering, hashing, containment, `index`, and `split`, and caches `.lower()` with `method_cache`. Study note: set/dict behavior depends on using folded instances on both sides because hashing is based on lowercase content.
