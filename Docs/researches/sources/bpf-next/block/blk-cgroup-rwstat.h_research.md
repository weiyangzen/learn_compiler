# Research: sources/bpf-next/block/blk-cgroup-rwstat.h

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/blk-cgroup-rwstat.h`
- Purpose: private legacy helper definitions for block-cgroup rw statistics, including counter layout, sampling structs, APIs, and inline update/read/reset helpers.
- Important symbols/configuration: `enum blkg_rwstat_type`, `struct blkg_rwstat`, `struct blkg_rwstat_sample`, and inline helpers `blkg_rwstat_add`, `blkg_rwstat_read`, `blkg_rwstat_total`, `blkg_rwstat_reset`, `blkg_rwstat_add_aux`, `blkg_rwstat_read_counter`.
- Key logic: accounting classifies I/O first by direction (`READ/WRITE/DISCARD`) and then by sync/async using `blk_opf_t` predicates. `aux_cnt` is reserved for aggregating dead-child stats and is excluded from local `read()` but included in recursive reads.
- Dependencies: private blkcg header `blk-cgroup.h`, percpu counters, atomics, and block op classification helpers.
- Integration role: consumed by policies that embed `struct blkg_rwstat`, notably BFQ stats fields visible in `bfq-iosched.h`.
- Risks: “do not use in new code” is important; semantics are compatibility-oriented. `blkg_rwstat_total` omits discard totals by design, which may surprise readers expecting full operation totals.
- Study notes: the header comments explain the aux/local/recursive split better than the implementation. Read this before interpreting BFQ `bfqg_stats` fields.
