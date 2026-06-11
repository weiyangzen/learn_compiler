# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstart.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstart.sh`
- Purpose: starts N `jitter.sh` workers and creates the shared stop-file sentinel.
- Important symbols: writes `${jittering_dir}/jittering` and backgrounds workers indexed `1..N`.
- Dependencies/integration: intended to be sourced/executed by the run scripts.
- Risks/study notes: no per-worker tracking beyond shell `wait`; assumes `jitter.sh` is on `PATH`.
