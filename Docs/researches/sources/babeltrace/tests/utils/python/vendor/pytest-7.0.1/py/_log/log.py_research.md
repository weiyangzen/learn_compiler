# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/log.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/log.py`
Purpose: simple producer/consumer logging system keyed by hierarchical keywords.

Important symbols/configuration: `Message`, `Producer`, `KeywordMapper`, `default_keywordmapper`, `setconsumer/getstate/setstate`, and consumers `File`, `Path`, `STDOUT`, `STDERR`, `Syslog`. `Producer.__getattr__` builds nested channels lazily.

Dependencies/integration: depends on `py.builtin.callable`, `sys.stdout/stderr`, and optional `syslog`. Meant for legacy `py.log` usage rather than stdlib `logging`.

Risks/study notes: global mutable `default_keywordmapper` means process-wide routing; producer names with `_` are rejected; no levels/formatters/locking; docstring itself flags the API as deprecated.
