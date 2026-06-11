# Research: sources/babeltrace/tests/ctf-writer/test_ctf_writer_trace.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/ctf-writer/test_ctf_writer_trace.py`
- Purpose: Python wrapper that executes the compiled `test-ctf-writer` binary and validates produced trace event count.
- Key symbols/config: creates a temp trace directory, runs binary test case `CTF writer: full` with `TEST_CTF_WRITER_TRACE_DIR`, then asserts `len(btu.tcmi_events(str(trace_dir))) == 100003`.
- Dependencies/integration/risks: depends on `bt_tests_utils`; integrates the C++ writer test with Python-side trace inspection. The expected count implicitly depends on the C++ test’s packet resize length default and written event inventory.
