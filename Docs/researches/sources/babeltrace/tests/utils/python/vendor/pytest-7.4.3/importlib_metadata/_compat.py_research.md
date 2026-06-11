# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_compat.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_compat.py`
- Purpose: version/runtime compatibility helpers for the backport.
- Important symbols: `install()` decorator appends a finder to `sys.meta_path`; `disable_stdlib_finder()` monkey-patches stdlib finders; `NullFinder`; `pypy_partial()`; `StrPath` type alias.
- Dependencies: stdlib `os/sys/platform`, optional `typing_extensions.Protocol`.
- Integration role: `MetadataPathFinder` uses `@install`, so importing the package changes metadata discovery precedence.
- Risks: monkey-patching stdlib import machinery is invasive and can interact badly with other meta-path customizations; `disable_stdlib_finder()` matches on module name/attribute shape.
- Study notes: this file explains why the vendored backport can coexist with stdlib `importlib.metadata`.
