# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_adapters.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_adapters.py`
- Purpose: adapts `email.message.Message` into metadata behavior expected by `importlib_metadata`.
- Important symbols: `Message` subclass repairs header indentation, exposes `json` view per PEP 566, and warns when `__getitem__` returns implicit `None`; `multiple_use_keys` marks headers that legally repeat.
- Dependencies: uses `_text.FoldedCase` for case-insensitive header keys and `_compat.pypy_partial` for warning stacklevel portability.
- Integration role: `Distribution.metadata` wraps parsed email metadata in this adapter, so downstream consumers get corrected header behavior and normalized JSON export.
- Risks: the adapter mutates `_headers` internals of `email.message.Message`, so it depends on CPython email implementation details; duplicate/malformed headers are tolerated more than strictly validated.
- Study notes: `json` is where metadata field multiplicity becomes structured Python data.
