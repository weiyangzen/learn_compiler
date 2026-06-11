# Research: sources/bpf-next/tools/perf/util/cgroup.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cgroup.c`
- Purpose: cgroup utility layer for perf event selection, expansion, lookup by id, and environment population.
- Important symbols/config: globals `nr_cgroups`, `cgrp_event_expanded`; constructors/refcount ops `cgroup__new/get/put`; CLI parsing `parse_cgroups`; wildcard expansion `evlist__expand_cgroup`; ID lookup tree `cgroup__findnew`, `cgroup__find`, `read_all_cgroups`.
- Dependencies: cgroupfs mount discovery, `evlist`/`evsel` cloning, metrics copying, regex/NFTW traversal, refcounts, `perf_env` cgroup tree locking, optional file-handle based cgroup ID extraction.
- Integration role: binds cgroups to events for stat/record scenarios, duplicates event lists per matched cgroup, and stores cgroup metadata in `perf_env` for trace decoding/reporting.
- Risks: global `nr_cgroups` state is order-sensitive; expansion clones event graphs and leader links manually; cgroups may disappear between discovery and open; regex matching is on full discovered list and can be expensive; `__cgroup__findnew` orders rb nodes with larger IDs to the left, which is unusual but internally consistent.
- Study notes: `list_cgroups` vs `match_cgroups` separates literal and regex workflows. The one-cgroup-to-many-events case in `parse_cgroups` intentionally shares a refcounted `struct cgroup`.
