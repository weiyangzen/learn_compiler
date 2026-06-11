# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter.c`
Purpose: validates cgroup iterator attach validation and traversal orders, including preorder/postorder, ancestors, self-only, children, early termination, dead cgroup handling, and `css_task` integration.

Important symbols/configuration: `read_from_cgroup_iter()` attaches an iterator with `bpf_iter_attach_opts`, reads its FD to exhaustion, and compares against `expected_output`. Subtests set BSS knobs like `terminal_cgroup` and `terminate_early`. `test_walk_dead_self_only()` explicitly destroys the target cgroup after creating the iterator and waits through RCU grace periods.

Dependencies/integration: uses `cgroup_iter.skel.h`, `iters_css_task.skel.h`, cgroup helpers, and libbpf iter APIs.

Risks: output strings are exact and include prologue/epilogue framing. Dead-cgroup behavior is timing-sensitive and relies on explicit RCU synchronization sleeps.

Study notes: this is the main behavioral spec for `BPF_CGROUP_ITER_*` traversal modes.
