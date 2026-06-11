# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_07.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_07.sh`
Purpose: daemon-kill stress for “user copy” mode. Key symbols: `run_io_and_kill_daemon`, `-u`, `--no_ublk_fixed_fd`, and optional `--per_io_tasks` with multiple threads. Integration role: complements `_06` the same way `_04` complements `_03`. Risks/study notes: mixed flag usage across targets means failures may reflect target-specific daemon transport choices as much as user-copy behavior.
