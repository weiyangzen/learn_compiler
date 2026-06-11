# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-lock.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-lock.sh`
- Purpose: extracts simple locktorture progress metrics from a scenario result directory.
- Important symbols: parses final `Writes: Total:` count from `console.log`, derives per-second rate from `locktorture.shutdown_secs` in `qemu-cmd`.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: purely grep/sed-based; absent markers just produce `-------`.
