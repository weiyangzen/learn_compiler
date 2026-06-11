# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/capture.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/capture.py`
Provides per-test stdout/stderr/stdin capture, both at Python stream and file-descriptor level. Important symbols are `CaptureBase`, `SysCapture*`, `FDCapture*`, `MultiCapture`, `CaptureManager`, `CaptureFixture`, and fixtures `capsys`, `capsysbinary`, `capfd`, `capfdbinary`; startup hooks install global capture early and handle Windows/colorama quirks. Dependencies are low-level `os.dup2`, temp files, `sys` stream swapping, pytest hooks/fixtures, and platform-specific console behavior. Integration role is broad: capture during collection and each runtest phase, report section attachment, and coordination with debugging/PDB. Risks are state-machine misuse (`started/suspended/done`), fd invalidation/dup semantics, Windows console edge cases, and interactions between global and fixture capture precedence.
