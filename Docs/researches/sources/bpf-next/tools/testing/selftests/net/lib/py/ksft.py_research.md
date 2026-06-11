# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/ksft.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/ksft.py`
Python kselftest mini-framework: provides assertion helpers (`ksft_eq`, `ksft_true`, etc.), TAP/KTAP emission (`ktap_result()`), filtering/listing via `_KsftArgs`, defer-queue flushing, disruptive-test gating, parametrized variants, and the main `ksft_run()/ksft_exit()` lifecycle. It depends on `utils` for defer state, `signal` for timeout/termination handling, and environment parsing in `ksft_setup()`; integration role is the standard test harness for Python selftests. Risks: global singleton state (`KSFT_RESULT`, `GLOBAL_DEFER_QUEUE`, `term_cnt`) means a process can only safely run one harness instance, and failures during defer cleanup can mask original issues. Study note: named variants and CLI include/exclude filtering are the main extensibility points.
