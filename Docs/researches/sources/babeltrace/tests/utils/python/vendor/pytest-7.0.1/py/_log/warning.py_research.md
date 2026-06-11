# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/warning.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_log/warning.py`
Purpose: custom deprecation-warning utilities that attach file/line info and support versioned API warnings.

Important symbols/configuration: custom `DeprecationWarning`, `_apiwarn`, and `warn`. `_apiwarn` can accept a filename substring string for dynamic stack traversal.

Dependencies/integration: uses `sys._getframe`, `inspect.getfile`, `py.code.getrawcode`, `py.path.local`, and stdlib `warnings.warn_explicit`. Intended for library-level deprecation notices with precise locations.

Risks/study notes: shadows builtin `DeprecationWarning` with a custom subclass of the same name; filename normalization strips `.pyc/.pyo/$py.class`; stack walking is brittle if frame layout changes.
