# Research: sources/bpf-next/net/core/netclassid_cgroup.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/netclassid_cgroup.c`
- Purpose: implements the `net_cls` cgroup subsystem state and classid propagation into socket cgroup metadata.
- Important symbols/config:
  - State conversion helpers: `css_cls_state()`, exported `task_cls_state()`.
  - CSS lifecycle: `cgrp_css_alloc()`, `cgrp_css_online()`, `cgrp_css_free()`.
  - Runtime propagation: `update_classid_sock()`, `update_classid_task()`, `cgrp_attach()`, `write_classid()`.
  - Exposes one legacy cgroup control file: `classid`.
- Dependencies:
  - cgroup core, task iteration, fd-table walking via `iterate_fd()`, socket/file conversion, `sock_cgroup_set_classid()`.
- Integration role: bridges cgroup policy to networking classification by rewriting `sk_cgrp_data` on existing sockets and inheriting parent classids for new cgroup states.
- Risks:
  - Updating existing sockets is potentially expensive; batching (`UPDATE_CLASSID_BATCH`) deliberately drops task lock periodically to avoid long stalls.
  - Only thread-group leaders are scanned, assuming shared file tables make per-thread traversal redundant.
- Study notes:
  - This is narrow, legacy-oriented code: one small cgroup controller with a lot of operational cost concentrated in descriptor iteration.
