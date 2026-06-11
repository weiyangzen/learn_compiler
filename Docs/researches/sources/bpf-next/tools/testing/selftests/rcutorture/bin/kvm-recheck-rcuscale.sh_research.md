# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale.sh`
- Purpose: rcuscale result summarizer, preferring ftrace analysis and otherwise parsing printk output.
- Important symbols: invokes `kvm-recheck-rcuscale-ftrace.sh`; awk fallback computes histogram and percentiles from `writer-duration` lines plus grace-period/batch counts.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: two-path analysis means output format depends on what data was captured.
