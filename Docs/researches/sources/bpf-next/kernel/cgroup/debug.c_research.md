# Research: sources/bpf-next/kernel/cgroup/debug.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/debug.c`
- Purpose: unstable debugging controller for inspecting cgroup core internals rather than enforcing policy.
- Important symbols/configuration: `debug_css_alloc()`, `debug_taskcount_read()`, `current_css_set_read()`, `cgroup_css_links_read()`, `cgroup_subsys_states_read()`, `cgroup_masks_read()`, `releasable_read()`, `debug_legacy_files`, `debug_files`, `debug_cgrp_subsys`, `enable_debug_cgroup()`.
- Dependencies: cgroup internal objects (`css_set`, `cgrp_cset_link`, subsystem arrays), `css_set_lock`, kernfs live locking, seq_file printing, refcount helpers.
- Integration role: exposes read-only introspection files for current task css_set membership, css links, subsystem-state inventory, subtree-control masks, and task counts; on v2 it is only enabled via `enable_debug_cgroup()` and marked `implicit_on_dfl`.
- Risks: outputs rely on internal locking discipline and can be large on busy systems; pointer exposure is guarded by `%pK` but still debug-oriented; names differ between legacy and v2 files (`cgroup_css_links` vs `css_links`, etc.).
- Study notes: this file is useful for understanding cgroup core relationships, especially how `css_set` refcounts differ from task counts and how threaded css_sets are represented.
