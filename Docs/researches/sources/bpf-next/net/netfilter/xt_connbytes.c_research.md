# Research: sources/bpf-next/net/netfilter/xt_connbytes.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_connbytes.c`
- Purpose: `connbytes` match comparing conntrack packet/byte counters or average packet size against a range.
- Key symbols: `connbytes_mt()`, direction/metric switches, accounting enablement check in `connbytes_mt_check()`.
- Dependencies: conntrack accounting extension, atomic64 counter reads, optional forced enabling of conntrack accounting.
- Integration role: stateful traffic-volume match for shaping/firewall thresholds.
- Risks/study notes: requires conntrack accounting; if accounting is disabled, checkentry enables it globally for the netns and warns; inverted ranges are encoded by `to < from`.
