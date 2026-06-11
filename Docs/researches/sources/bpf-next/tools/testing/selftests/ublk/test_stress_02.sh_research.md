# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_02.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_02.sh`
Purpose: stress test for killing the ublk daemon during I/O, across queue counts `1` and `4`. Important symbols: `run_io_and_kill_daemon`, target mix (`null`, `loop`, `stripe`), and per-queue loop. Integration role: recovery/crash-path exercise for daemon death instead of orderly remove. Risks/study notes: same background-job result aggregation caveat as `_01`; behavior is feature- and timing-sensitive because daemon death races with fio and teardown.
