# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstop.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstop.sh`
- Purpose: stops all jitter workers by removing the sentinel file and waiting for child jobs.
- Important symbols: `rm -f ${jittering_dir}/jittering` then `wait`.
- Dependencies/integration: complement to `jitterstart.sh`.
- Risks/study notes: only waits for children of the current shell context.
