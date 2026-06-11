# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/code.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_code/code.py`
Purpose: core introspection and exception-rendering layer for vendored `py`, wrapping Python code objects, frames, tracebacks, and exception formatting.

Important symbols/configuration: `Code`, `Frame`, `TracebackEntry`, `Traceback`, `ExceptionInfo`, `FormattedExcinfo`, terminal repr classes, `patch_builtins`/`unpatch_builtins`, and `getrawcode`. Formatting supports `short`, `long`, `native` traceback styles, optional locals/function args, relative vs absolute paths, and recursion detection via compiled `co_equal`.

Dependencies/integration: tightly coupled to `py.code.Source`, `py.path.local`, `py.io.saferepr`, `py.io.TerminalWriter`, and `traceback.format_exception`. `__tracebackhide__` is respected for filtering internal frames. This is the backbone behind assertion/debug output in pytest-era tooling.

Risks/study notes: heavy Python 2/3 compatibility branches; broad `except:` blocks intentionally avoid secondary failures during reporting; `patch_builtins` globally mutates `AssertionError` and `compile`; recursion detection evaluates locals equality, which can execute user `__eq__`; filename/path fallback may return raw strings instead of `LocalPath`.
