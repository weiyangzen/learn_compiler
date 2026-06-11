# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/utils.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/utils.py`
- Purpose: filename parsing and normalization helpers for Python package artifacts.
- Important symbols: `canonicalize_name()`, `is_normalized_name()`, `canonicalize_version()`, `parse_wheel_filename()`, `parse_sdist_filename()`, error classes.
- Dependencies: local `tags.parse_tag`, `version.Version`.
- Integration role: supports wheel/sdist validation and standardized name/version normalization across the vendored packaging stack.
- Risks: wheel parsing assumes PEP 427 dash counts and simple project-name checks; build tag parsing is regex-based and strict; invalid versions raise packaging-specific exceptions.
- Study notes: `canonicalize_name()` implements PEP 503 normalization and is reused widely beyond filename parsing.
