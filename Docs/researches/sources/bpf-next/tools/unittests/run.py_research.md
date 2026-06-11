# Research: sources/bpf-next/tools/unittests/run.py

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/unittests/run.py`
- Purpose: simple Python unittest discovery entry point for the `tools/unittests` tree.
- Important symbols/config: computes `TOOLS_DIR`, prepends it to `sys.path`, discovers `test*.py` under `tools/unittests`, then runs the suite via `TestUnits().run("", suite=suite)`.
- Dependencies/integration: depends on `lib.python.unittest_helper.TestUnits`; meant to be the top-level local runner for these Python unit tests.
- Risks/study notes: no argument parsing or filtering here; all customization must come from `TestUnits` or environment.
