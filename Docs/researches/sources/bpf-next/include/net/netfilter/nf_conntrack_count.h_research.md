# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_count.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_count.h`
Purpose: per-key connection counting support for limits/matches. Important symbols are `nf_conncount_list`, opaque `nf_conncount_data`, and APIs for init/destroy/count/add/gc/cache free. Dependencies are skbuff, tuple, zone, spinlocks, and lists; integration role is a side data structure layered over conntrack for counting active matching flows. Study note: each list tracks its own last-GC timestamps/counts, hinting at localized garbage collection.
