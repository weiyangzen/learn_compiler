# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck.sh`
- Purpose: top-level result checker over one or more rcutorture run trees.
- Important symbols: loops through scenario dirs, dispatches suite-specific `kvm-recheck-${TORTURE_SUITE}.sh`, runs `configcheck.sh`, `parse-build.sh`, `parse-console.sh`, aggregates KCSAN summaries, and counts build/runtime/config errors.
- Dependencies/integration: central post-processing entry point; relies on directory conventions from `kvm.sh`/`kvm-test-*`.
- Risks/study notes: shell-heavy and convention-heavy; missing files are interpreted as build failures, qemu failures, or build-only runs depending on markers present.
