# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/junitxml.py

Source group: `group-000049-b4c85e9cce88`
Grouped report: `Docs/researches/groups/group-000049-b4c85e9cce88_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/junitxml.py`
- Purpose: builtin plugin that converts test and collection results into JUnit XML for CI consumers. It also exposes fixtures for adding per-test and per-suite metadata.
- Important symbols/config: `xml_key` stash entry, `bin_xml_escape`, `families` (`legacy`/`xunit1`/`xunit2`), `_NodeReporter`, and `LogXML`. CLI/ini surface is `--junitxml`, `--junitprefix`, `junit_suite_name`, `junit_logging`, `junit_log_passing_tests`, `junit_duration_report`, and `junit_family`.
- Dependencies/integration/risk: integrates by registering `LogXML` in `pytest_configure`, then consuming `pytest_runtest_logreport`, `pytest_collectreport`, `pytest_sessionfinish`, and summary hooks. Notable risks are xdist-ordering hacks via `open_reports`, attribute filtering under `xunit2`, the documented `record_testsuite_property` xdist limitation, and the fact `bin_xml_escape` is a user-visible sanitization scheme rather than true XML entity escaping.
