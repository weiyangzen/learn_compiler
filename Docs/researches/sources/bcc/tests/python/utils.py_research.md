# Research: sources/bcc/tests/python/utils.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/utils.py`
- Purpose: shared test helpers for environment detection, optional-failure annotation, binary presence checks, namespace subprocess wrapper, and kernel version gating.
- Important symbols/configuration: `mayFail`, `skipUnlessHasBinaries`, `NSPopenWithCheck`, `kernel_version_ge()`, `has_executable()`.
- Dependencies: `pyroute2.NSPopen`, `traceback`, `shutil`, `logging`, `os`, `re`.
- Integration role: central support module used across the Python test suite for skips and soft-fail behavior.
- Risks: `mayFail` logs an expected failure but then re-raises, so its effect depends on unittest behavior around the wrapper; it is not a transparent suppressor. `kernel_version_ge` parses only major/minor from `os.uname()[2]`.
- Study notes: read this before interpreting `@mayFail` and `@skipUnless(kernel_version_ge(...))` in the tests.
