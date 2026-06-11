# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/local.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_path/local.py`
Purpose: concrete local filesystem path implementation with file IO, traversal, import helpers, tempdir management, and OS metadata operations.

Important symbols/configuration: `LocalPath`, `Stat`, `PosixPath`, `getuserid/getgroupid`, `copychunked`, `copymode`, `copystat`, `isimportable`, and classmethods `mkdtemp`, `make_numbered_dir`, `sysfind`. `pyimport(..., ensuresyspath='importlib')` is a notable import mode for isolated `.py` files.

Dependencies/integration: extends `common.PathBase`, wraps most OS calls with `py.error.checked_call`, and is heavily used by traceback/source/capture/process modules.

Risks/study notes: rich but stateful API with many filesystem side effects; `make_numbered_dir` includes lockfile/GC logic and race handling; `pyimport` mutates `sys.path` and checks import mismatches against `__file__`; Windows and POSIX branches differ materially; broad exception swallowing appears in cleanup/GC code.
