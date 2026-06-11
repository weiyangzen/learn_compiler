# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/_re.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/_re.py`
- Purpose: regex and conversion helpers for TOML numeric and temporal literals.
- Important symbols: compiled `RE_NUMBER`, `RE_LOCALTIME`, and `RE_DATETIME`; `match_to_datetime`, `match_to_localtime`, and `match_to_number` convert regex matches into `date`/`datetime`/`time`/numeric values; `cached_tz()` memoizes timezone objects.
- Dependencies: `datetime` types, `re`, `lru_cache`, and `ParseFloat` from `tomli._types`.
- Integration role: separates heavy literal recognition/conversion from the main parser loop for cleaner control flow and reuse.
- Risks/study notes: `match_to_number()` delegates float conversion to caller-supplied `parse_float`, so behavior for `nan`/`inf` and precision is policy-driven; regexes are permissive enough to match candidate tokens, with semantic validation deferred to conversion functions.
