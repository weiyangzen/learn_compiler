# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-scf.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-scf.sh`
- Purpose: summarizes `scftorture` handler invocation count and rate.
- Important symbols: extracts `scf_invoked_count ver:` from `console.log` and optional per-second rate from `scftorture.shutdown_secs`.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: minimal summary only; no deeper diagnostics.
