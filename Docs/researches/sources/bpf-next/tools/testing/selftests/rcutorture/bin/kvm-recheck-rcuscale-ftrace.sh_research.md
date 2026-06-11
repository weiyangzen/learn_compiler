# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale-ftrace.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale-ftrace.sh`
- Purpose: analyzes rcuscale runs using ftrace dump data when available.
- Important symbols: parses `rcu_exp_grace_period` start/end/done trace lines, builds histograms and percentiles, tracks piggybacking and lost events.
- Dependencies/integration: fallback/priority analyzer called by `kvm-recheck-rcuscale.sh`.
- Risks/study notes: requires enough ftrace records; otherwise exits nonzero so the caller can fall back to printk-based analysis.
