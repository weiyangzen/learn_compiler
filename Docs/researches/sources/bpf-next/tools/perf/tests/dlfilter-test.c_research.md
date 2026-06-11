# Research: sources/bpf-next/tools/perf/tests/dlfilter-test.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/dlfilter-test.c`
- Purpose: end-to-end test of the dlfilter C API by synthesizing a `perf.data`, compiling a tiny test program, and running `perf script --dlfilter ...` against API-versioned filter shared objects.
- Important symbols/config: `test_data` bundles machine paths, symbol addresses, and filenames; `write_attr/comm/mmap/sample()` synthesize the stream; `check_filter_desc()` validates dlfilter metadata; `run_perf_script()` tests both normal and “early” modes.
- Dependencies/integration: requires `gcc`, a runnable `perf` binary, dlfilter `.so` files under the perf install tree, and perf header/synthetic-event APIs.
- Risks/study notes: shell command construction is string-based and path-sensitive; the test is environment-heavy and may skip if tools or dlfilters are absent; only API versions `0` and `2` are covered.
