# Research: sources/bcc/tests/cc/usdt_test_lib.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/usdt_test_lib.cc`
- Purpose: shared-library USDT fixture used by probe-discovery tests.
- Important symbols/config: `extern "C" int lib_probed_function()` emits `FOLLY_SDT(libbcc_test, sample_lib_probe_1, an_int)`.
- Dependencies: Folly tracepoint macros, `getpid`.
- Integration role: gives USDT tests a probe that lives in a shared object rather than the main executable.
- Risks/study note: probe name/provider are hard-coded into multiple tests, so renaming breaks discovery expectations.
