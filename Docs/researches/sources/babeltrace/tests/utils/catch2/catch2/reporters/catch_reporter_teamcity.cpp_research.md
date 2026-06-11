# Research: sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_teamcity.cpp

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_teamcity.cpp`
Implements TeamCity service-message output with escaping rules for `|`, quotes, newlines, and brackets. Key behavior: starts/finishes suites and tests, converts failed/skipped assertions into `testFailed`/`testIgnored`, emits captured stdout/err, and prints section headers only once per section path using `m_headerPrintedForThisSection`; dependencies include timer, textflow, shared helpers, and string manipulation. Risk is CI-protocol correctness: escaping and message text composition must stay exact or TeamCity parsing breaks.
