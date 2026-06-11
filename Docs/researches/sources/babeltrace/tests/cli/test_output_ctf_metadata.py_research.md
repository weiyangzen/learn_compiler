# Research: sources/babeltrace/tests/cli/test_output_ctf_metadata.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_output_ctf_metadata.py`
- Purpose: tests `-o ctf-metadata` for valid-trace success, exact metadata output, and invalid input failure.
- Key symbols/config: success case runs CLI with a known trace; output case compares stdout to `test-output-ctf-metadata.expect`; failure case intentionally passes the whole traces root.
- Dependencies/integration/risks: depends on `bt_tests_utils` and `bt_tests_cli_utils`. This is a direct golden test for metadata-only emission, so any metadata normalization change will surface here.
