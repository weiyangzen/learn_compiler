# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/capture.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/capture.py`
Purpose: pytest’s per-test I/O capture plugin. It wires CLI capture selection into runtime stream/file-descriptor redirection, then attaches captured stdout/stderr to collection and test reports.

- Important symbols: `pytest_addoption()` adds `--capture` and `-s`; `CaptureManager` orchestrates global vs fixture capture; `CaptureFixture` backs `capsys`, `capsysbinary`, `capfd`, `capfdbinary`; `SysCapture*` swaps `sys.std*`; `FDCapture*` uses `os.dup2` on real FDs; `MultiCapture` coordinates stdin/stdout/stderr as a unit; `CaptureResult` is a tuple-like result carrier.
- Configuration/modes: supported methods are `fd`, `sys`, `no`, `tee-sys`; `tee-sys` mirrors writes to original streams while still buffering.
- Dependencies/integration: registered in `pytest_load_initial_conftests`; depends on `_pytest.config` hooks, `_pytest.fixtures.fixture`, report APIs via `item.add_report_section()`, and Windows-specific workarounds for `colorama` and `io._WindowsConsoleIO`.
- Risks: complex state machines (`initialized/started/suspended/done`) around capture objects; `FDCapture.writeorg()` hardcodes UTF-8 for text mode; Windows console and invalid-FD handling are subtle and platform-sensitive.
- Study notes: fixture capture takes precedence over global capture; `global_and_fixture_disabled()` is the escape hatch used by fixtures and debugging to temporarily restore real stdio.
