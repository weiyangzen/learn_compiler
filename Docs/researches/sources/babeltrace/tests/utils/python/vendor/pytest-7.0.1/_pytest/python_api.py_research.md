# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python_api.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/python_api.py`
- Purpose: user-facing Python assertion helpers for approximate numeric comparison (`pytest.approx`) and exception checking (`pytest.raises`).
- Important symbols: `ApproxBase` plus concrete `ApproxScalar`, `ApproxDecimal`, `ApproxSequencelike`, `ApproxMapping`, and `ApproxNumpy`; `approx()` dispatches by expected-value shape/type; `RaisesContext` implements context-manager `raises`; `raises()` also supports legacy callable form.
- Dependencies/configuration: uses `_pytest._code.ExceptionInfo`, `fail`, numeric ABCs, `Decimal`, optional already-imported `numpy`, and regex matching for `match=`.
- Integration role: these helpers sit on the public pytest API surface and are reused indirectly by user tests, assertion rendering, and warning/error workflows.
- Risks: approximate comparison is asymmetric around the expected value; nested dicts/sequences are rejected in `_check_type`; `_as_numpy_array` only works if `numpy` is already imported and contains a suspicious `hasattr("obj", "__array_interface__")` check that reads like a bug or portability trap; `raises` callable form can be less readable and only checks exceptions thrown during the direct call.
- Study notes: for failure diagnostics, `_repr_compare` methods assemble mismatch tables; tolerance logic lives entirely in `ApproxScalar.tolerance`; `RaisesContext.__exit__` is the critical path for type narrowing and regex validation.
