# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_text.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_text.py`
- Purpose: case-insensitive string type used for metadata keys.
- Important symbols: `FoldedCase` overrides comparison, hashing, containment, `index`, and `split`; `lower()` is per-instance cached with `method_cache`.
- Dependencies: stdlib `re`, local `_functools`.
- Integration role: enables case-insensitive metadata header handling without repeatedly lowercasing raw strings.
- Risks: asymmetric containment remains (`FoldedCase('x') in 'X'` is false), hence the `in_()` helper; subclassing `str` with altered equality/hash can surprise generic code.
- Study notes: useful to understand why metadata key sets in `_adapters` use wrapped strings.
