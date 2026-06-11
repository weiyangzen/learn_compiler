# Research: sources/babeltrace/tests/lib/conds/conftest.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/lib/conds/conftest.py`
- Purpose: custom pytest collector/executor for condition-trigger binaries that are expected to abort.
- Key symbols/config: parses JSON from `conds-triggers.bin list` into `_CondTriggerDescriptor`s, distinguishing `pre` vs `post` by `cond-id` prefix; `_CondTriggerTestItem.runtest()` runs `conds-triggers run <name>`, enforces timeout, expects `SIGABRT` on POSIX, and checks `stderr` for `Condition ID: ...`; `pytest_collect_file()` activates only for `conds-triggers.cpp`.
- Dependencies/integration/risks: depends on `tjson`, `pytest`, `subprocess`, and `bt_tests_utils`. This harness is tightly coupled to the CLI contract of `conds-triggers.bin` and to libbabeltrace’s abort/reporting behavior.
