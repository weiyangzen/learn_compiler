# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_itertools.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_itertools.py`
- Purpose: lightweight iterable helpers.
- Important symbols: `unique_everseen()` preserves order while deduplicating; `always_iterable()` normalizes scalars/`None`/iterables.
- Dependencies: stdlib `itertools.filterfalse`.
- Integration role: `_unique(distributions())` deduplicates distributions by normalized name; `_top_level_inferred()` safely iterates possibly-missing `dist.files`.
- Risks: `unique_everseen()` stores all seen keys in memory; `always_iterable()` treats strings/bytes specially by default, which callers must remember.
- Study notes: these utilities keep higher-level code branch-light.
