# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.sh`
Purpose: shell harness for `conntrack_reverse_clash`, installing an always-unmatched masquerade rule so NAT creates null bindings, then flushing conntrack repeatedly in parallel. Important pieces are the `POSTROUTING` nft nat table and background `do_flush()`. Dependencies: `nft`, `conntrack`, the compiled helper binary. Risks/study notes: pass/fail is binary execution outcome plus optional conntrack dumps on failure.
