# Research: sources/bpf-next/tools/testing/selftests/kselftest/ktap_helpers.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest/ktap_helpers.sh`
- Purpose: shell helpers for TAP version 13 / KTAP-style reporting, mirroring the C/Python helpers.
- Important symbols: counters `KTAP_CNT_*`, exit codes `KSFT_*`, `ktap_print_header()`, `ktap_set_plan()`, `ktap_test_pass/fail/skip/xfail`, `ktap_finished()`, `ktap_print_totals()`.
- Dependencies/config: plain POSIX-ish shell.
- Integration role: reused by shell-based harnesses such as `kho/vmtest.sh` and sourced by `runner.sh`.
- Risks: unquoted expansions in helper output are acceptable for simple descriptions but can mangle strings with whitespace/shell metacharacters.
- Study notes: this is the shell analogue of `kselftest.h`, with explicit support for `XFAIL` that `ksft.py` lacks.
