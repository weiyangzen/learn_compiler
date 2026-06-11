# Research: sources/bpf-next/tools/testing/selftests/rseq/run_timeslice_test.sh

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/run_timeslice_test.sh`
- Purpose: wrapper to run `slice_test` only when optimized rseq mode is supported, again with glibc registration disabled.
- Important config: exports `GLIBC_TUNABLES`, checks `./check_optimized`, then runs `./slice_test`.
- Dependencies/integration: supports the time-slice-extension test flow; expected to be used with kernels exposing the new prctl/syscall behavior.
- Risks: silent skip on unsupported optimized mode may hide missing kernel coverage if not watched.
- Study notes: unlike most other tests, this one is explicitly tied to optimized mode support.
