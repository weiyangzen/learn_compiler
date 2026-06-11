# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-build.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-build.sh`
- Purpose: build-log checker for RCU-focused warnings and errors.
- Important symbols: requires evidence of compilation (`CC` or trust-make markers), flags any `error:`, and treats warnings in `include/linux/*rcu*.h`, `kernel/rcu/*`, or undefined references as notable via `print_warning`.
- Dependencies/integration: sourced helpers from `functions.sh`; used during run and recheck phases.
- Risks/study notes: warning classification is intentionally RCU-centric, not generic compiler hygiene.
