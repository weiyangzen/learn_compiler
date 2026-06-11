# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-end-run-stats.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-end-run-stats.sh`
- Purpose: end-of-run summarizer for a results directory.
- Important symbols: logs timestamps, runs `kcsan-collapse.sh`, invokes `kvm-recheck.sh`, appends its output to `log`, and returns the recheck exit code.
- Dependencies/integration: sources `functions.sh`.
- Risks/study notes: summary quality entirely depends on downstream recheck scripts.
