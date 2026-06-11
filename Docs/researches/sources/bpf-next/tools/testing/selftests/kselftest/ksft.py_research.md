# Research: sources/bpf-next/tools/testing/selftests/kselftest/ksft.py

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest/ksft.py`
- Purpose: minimal Python implementation of KTAP-style helpers modeled after `kselftest.h`.
- Important symbols: `KSFT_PASS/FAIL/SKIP`, global counters `ksft_cnt`, `print_header()`, `set_plan()`, `test_result_*()`, `finished()`.
- Dependencies/config: pure Python stdlib only.
- Integration role: gives Python selftests a lightweight way to produce output compatible with the broader selftest harness.
- Risks: tracks only pass/fail/skip, not xfail/xpass/error; output totals hard-code those missing categories to zero.
- Study notes: state is module-global, so importing and reusing across multiple independent test suites in one process would need manual reset.
