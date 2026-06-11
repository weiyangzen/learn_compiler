# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_dump_flush.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_dump_flush.sh`
Purpose: trivial wrapper running `./conntrack_dump_flush` inside a fresh network namespace. Integration role: isolates the kselftest binary from host conntrack state. Study note: no extra assertions or cleanup beyond `unshare -n`.
