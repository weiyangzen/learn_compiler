# Research: sources/bpf-next/tools/perf/util/cgroup.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cgroup.h`
- Purpose: declaration surface for cgroup handling.
- Important symbols/config: `struct cgroup` contains rb node, stable numeric id, name, open fd, and refcount; exported globals `nr_cgroups`, `cgrp_event_expanded`.
- Dependencies: `util/env.h`, Linux refcount/rbtree types, and forward declarations for `evlist`, `option`.
- Integration role: shared interface for CLI parsing, event setup, and perf environment metadata consumers.
- Risks: callers must respect ownership via `cgroup__get/put`; `fd` validity depends on whether object was created with `do_open`.
- Study notes: `read_cgroup_id` is stubbed out when `HAVE_FILE_HANDLE` is absent, so code must tolerate unavailable stable IDs.
