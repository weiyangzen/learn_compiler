# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_06.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_06.sh`
Purpose: removal stress for “user copy” mode rather than zero-copy. Important flags: `-u` and later `-u --nthreads 8 --per_io_tasks`; targets are `null`, `loop`, `stripe`. Integration role: coverage for the alternate data path so regressions are not hidden by only testing zero-copy. Risks/study notes: same concurrency/result-reporting caveats as earlier stress scripts.
