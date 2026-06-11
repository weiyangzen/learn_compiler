# Research: sources/babeltrace/tests/cli/test_trace_read.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_trace_read.py`
- Purpose: broad smoke test that all known “succeed” traces are readable and all known “fail” traces are rejected.
- Key symbols/config: `pytest_generate_tests()` dynamically parametrizes `succeed_trace` and `fail_trace` from `common-data/ctf-traces/1`; tests check success with `check=True` or non-zero return code.
- Dependencies/integration/risks: depends on CLI utils and fixture directory structure. Coverage is limited to CTF version 1 in this file.
