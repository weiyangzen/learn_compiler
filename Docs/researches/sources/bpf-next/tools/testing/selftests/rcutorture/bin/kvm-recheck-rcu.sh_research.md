# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcu.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcu.sh`
- Purpose: extracts rcutorture progress and selected warning signals from `console.log`.
- Important symbols: GP count from `ver:`, end-test state extraction, forward-progress line extraction, and “Reader Batch close calls” heuristic that escalates to warning/bug.
- Dependencies/integration: sources `functions.sh`; used by `kvm-recheck.sh` for `TORTURE_SUITE=rcu`.
- Risks/study notes: heuristics are suite-specific and log-format dependent; it may emit `console.log.rcu.diags` for suspicious close-call rates.
