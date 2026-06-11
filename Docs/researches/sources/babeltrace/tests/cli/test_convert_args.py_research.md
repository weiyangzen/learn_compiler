# Research: sources/babeltrace/tests/cli/test_convert_args.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_convert_args.py`
- Purpose: large golden test matrix for the legacy `convert` command’s `--run-args` expansion and failure diagnostics.
- Key symbols/config: `test_convert_run_args_success()` compares exact generated run arguments; `test_convert_run_args_failure()` checks non-zero exit, empty stdout, and expected `stderr` substrings. Cases cover implicit source/sink insertion, name collision renaming, trimmer/debug-info insertion, legacy `-i/-o`, field/name projection, clock options, and option-conflict errors.
- Dependencies/integration/risks: depends on `shlex`, `pytest`, and `bt_tests_cli_utils`; this file is effectively a spec for CLI argument normalization. Risks are brittle string expectations and dense behavioral coupling: small CLI wording or ordering changes can break many cases.
