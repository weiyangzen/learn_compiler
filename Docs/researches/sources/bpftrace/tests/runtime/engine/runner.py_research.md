# Research: sources/bpftrace/tests/runtime/engine/runner.py

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/engine/runner.py`
Purpose: executes runtime tests, manages environment/setup/cleanup, namespaces, feature gating, output matching, and timeout handling. Important symbols/configuration: `Runner` status enum and helpers; `prepare_bpf_call()` builds `bpftrace --verify-llvm-ir` commands and AOT variants; `get_bpffeature()` parses `bpftrace --info` once via `lru_cache`; `run_test()` handles kernel/version/env/feature skips, `BEFORE/AFTER/SETUP/CLEANUP`, optional new PID namespaces with `unshare`/`nsenter`, attachment notification via `__BPFTRACE_NOTIFY_PROBES_ATTACHED`, and expectation checks for text/regex/file/json/ndjson. Dependencies/integration: imports `cmake_vars`, `LooseVersion`, `subprocess`, `signal`, and environment `BPFTRACE_RUNTIME_TEST_EXECUTABLE`. Risks/study notes: heavy shell/process orchestration is Linux-specific and timing-sensitive; attachment still has a separate hardcoded `ATTACH_TIMEOUT` due to known hangs, so this file is a likely source of flaky CI.
