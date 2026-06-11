# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/python_api.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/python_api.py`
- Purpose: implements two core test helpers, `pytest.approx()` for tolerant equality and `pytest.raises()` for exception assertions.
- Important symbols: `ApproxBase` plus specializations `ApproxScalar`, `ApproxDecimal`, `ApproxSequenceLike`, `ApproxMapping`, `ApproxNumpy`; factory `approx()`. Exception helper `raises()` and context manager `RaisesContext`.
- Dependencies: relies on `_pytest._code.ExceptionInfo` for captured exceptions, `_pytest.outcomes.fail` for assertion failures, and optional `numpy` via `sys.modules`.
- Integration role: these are user-facing assertion APIs used widely by tests; sequence/mapping/numpy wrappers normalize comparisons but delegate actual numeric tolerance logic to `ApproxScalar`.
- Risks: `_as_numpy_array()` checks `hasattr("obj", "__array_interface__")` against the literal string `"obj"` instead of the object, so `__array_interface__` detection is effectively broken unless `__array__` exists. `approx()` is intentionally asymmetric because relative tolerance is based on expected values.
- Study notes: `ApproxScalar.tolerance` chooses `max(relative, absolute)` except when only `abs` is explicitly set; `RaisesContext.__exit__` returns `False` for unexpected exception types so normal exception propagation still happens.
