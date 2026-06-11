# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/exceptiongroup/_exceptions.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/exceptiongroup/_exceptions.py`
- Purpose: pure-Python backport of `BaseExceptionGroup`/`ExceptionGroup` semantics for pre-3.11 Python.
- Important symbols: `BaseExceptionGroup`, `ExceptionGroup`, `subgroup()`, `split()`, `derive()`, helper `get_condition_filter()`, `_derive_and_copy_attributes()`.
- Dependencies: `typing_extensions.TypeVar` on older Python, `inspect.getmro`, `functools.partial`.
- Integration role: provides grouped-exception types used by runner teardown aggregation and the vendored exceptiongroup package.
- Risks: subgroup/split matching uses direct-subclass ancestry logic via `check_direct_subclass()`, which is intentionally stricter than generic `isinstance` expectations in some cases.
- Study notes: `__new__` auto-upgrades `BaseExceptionGroup` to `ExceptionGroup` if all contained exceptions subclass `Exception`; `derive()` preserves message but returns a fresh group object.
