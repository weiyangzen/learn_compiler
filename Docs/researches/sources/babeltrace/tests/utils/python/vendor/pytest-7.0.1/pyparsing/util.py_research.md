# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/util.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/util.py`
- Purpose: shared low-level utilities for position tracking, compatibility wrappers, regex helpers, flattening, and memo/cache implementations.
- Important symbols: `col`, `lineno`, and `line` are `lru_cache`d coordinate helpers; `__config_flags` is a dynamic flag base; `_UnboundedCache`, `_FifoCache`, `LRUMemo`, and `UnboundedMemo` implement parser caching strategies; `replaced_by_pep8()` builds deprecated alias wrappers while preserving metadata.
- Dependencies: `inspect`, `warnings`, `types`, `collections`, `itertools`, `functools`, and typing utilities.
- Integration role: foundational support module reused by exceptions, helpers, and likely parser core for diagnostics and memoization.
- Risks/study notes: `_collapse_string_to_ranges()` canonicalizes and compresses character sets for regex use, so ordering is intentionally lost; cache helpers are lightweight and custom rather than feature-rich, which keeps parse hot paths small but makes behavior worth rechecking during bug hunts.
