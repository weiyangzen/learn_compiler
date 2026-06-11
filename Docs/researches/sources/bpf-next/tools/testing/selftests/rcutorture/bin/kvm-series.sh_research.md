# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-series.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-series.sh`
- Purpose: runs the same config set across a series of commits, building first and then executing successful builds.
- Important symbols: enumerates commits via `git log --pretty=format:%h`, launches `kvm.sh --build-only` per config/commit, records runnable cases in `torunlist`, then runs them via `kvm-again.sh` with CPU-budget batching.
- Dependencies/integration: depends on git state, `kvm.sh`, `kvm-again.sh`, and the standard results directory layout.
- Risks/study notes: explicitly not a `git bisect` replacement; it rewrites checkout state and assumes current tree is safe to detach/rebuild.
