# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/capture.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_io/capture.py`
Purpose: stdout/stderr/stdin capture utilities, both at file-descriptor level and `sys.*` object level.

Important symbols/configuration: `FDCapture`, `StdCaptureFD`, `StdCapture`, `dupfile`, `EncodedFile`, `DontReadFromInput`, `TextIO`, `BytesIO`, and `devnullpath`. `patchsys` optionally swaps `sys.stdin/stdout/stderr`; `mixed=True` merges stderr into stdout.

Dependencies/integration: uses `os.dup/dup2`, `tempfile`, `StringIO`/`io`, and `py.builtin._totext`. This underpins test-output capture and integrates with terminal/reporting code.

Risks/study notes: descriptor manipulation is process-global; `done()`/`start()` ordering matters; stdin capture replaces reads with hard failure to avoid hangs; mixed text/bytes behavior differs by Python version; `writeorg` uses a temp file plus `dup2`, which is non-obvious and not thread-safe.
