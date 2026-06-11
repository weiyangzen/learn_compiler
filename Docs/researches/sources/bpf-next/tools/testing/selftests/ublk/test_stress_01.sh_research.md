# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_01.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_01.sh`
Purpose: concurrent stress test for device removal while I/O is active. Key symbols: wrapper `ublk_io_and_remove()` around `run_io_and_remove`, three background jobs for `null`, `loop`, and `stripe` targets, and shared `ERR_CODE` updated on failure. Integration role: stresses teardown and multiprocess concurrency across target implementations. Risks/study notes: `ERR_CODE` is process-local in background subshells, so failure signaling relies on `_show_result` side effects rather than robust aggregation.
