# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/junitxml.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/junitxml.py`
- Purpose: builtin JUnit XML reporting plugin that turns pytest reports into Jenkins/xUnit-compatible XML output and exposes fixtures for adding report metadata.
- Important symbols/config:
  - `xml_key` stores active `LogXML` instance in `Config.stash`.
  - `pytest_addoption()` registers `--junitxml`, `--junitprefix` and ini settings `junit_suite_name`, `junit_logging`, `junit_log_passing_tests`, `junit_duration_report`, `junit_family`.
  - `LogXML` is the plugin/controller; `_NodeReporter` aggregates per-test XML fragments.
  - Fixtures: `record_property`, `record_xml_attribute`, `record_testsuite_property`.
- Dependencies/integration:
  - Registered in `pytest_configure()` only on controller process (`not hasattr(config, "workerinput")`).
  - Consumes `TestReport`/collection reports, terminal summary, and session hooks.
  - Uses `FixtureRequest` to surface metadata-recording helpers into tests.
- Notable implementation details:
  - `bin_xml_escape()` visually replaces invalid XML chars instead of emitting numeric XML entities.
  - `families` controls which testcase attributes survive for `xunit1` vs `xunit2`.
  - `pytest_runtest_logreport()` handles xdist-interlaced ordering and special “double fail” cases where call fails and teardown errors later.
  - Report duration is accumulated across phases depending on `junit_duration_report`.
- Risks:
  - `merge_family()` assumes list-valued family entries and performs cross-product-style nested iteration; safe for current small maps but brittle/generalization-unfriendly.
  - `record_xml_attribute` is marked experimental and incompatible with stricter xunit families.
  - `record_testsuite_property` explicitly does not work with xdist.
- Study notes:
  - Main flow: `pytest_configure` -> `LogXML.pytest_runtest_logreport/pytest_collectreport` -> `pytest_sessionfinish` emits XML.
  - Per-test XML shape is easiest to understand through `_NodeReporter.record_testreport()` and `append_*()` methods.
