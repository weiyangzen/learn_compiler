# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/debugging.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/debugging.py`
Purpose: integration with `pdb` for `--pdb`, `--pdbcls`, and `--trace`, including capture suspension and post-mortem debugging.

- Important symbols: `pytest_addoption()` defines debugger flags; `pytest_configure()` replaces `pdb.set_trace` with `pytestPDB.set_trace`; `pytestPDB` owns debugger lifecycle, custom PDB subclass wrapping, and capture coordination; `PdbInvoke` enters post-mortem on failures; `PdbTrace`/`wrap_pytest_function_for_tracing()` inject immediate breakpoints into test calls.
- Dependencies/integration: tightly coupled to `CaptureManager`, terminal writer creation from `_pytest.config`, failure reports, and hook notifications `pytest_enter_pdb`/`pytest_leave_pdb`.
- Risks: monkeypatches global `pdb.set_trace`; nested debugging handled via `_recursive_debug`; custom `--pdbcls` import path parsing can fail at runtime and becomes `UsageError`.
- Study notes: wrapped PDB resumes capture only on `continue`; `do_quit` escalates to `outcomes.exit("Quitting debugger")`, making debugger exit a test-session control action rather than a raw `bdb.BdbQuit`.
