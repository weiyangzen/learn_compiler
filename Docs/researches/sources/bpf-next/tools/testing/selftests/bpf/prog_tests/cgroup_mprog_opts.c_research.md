# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_opts.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_opts.c`
Purpose: tests ordered multi-program attach/detach/query APIs and option structs for both raw program and link-based cgroup attachment.

Important symbols/configuration: `assert_mprog_count()` is the shared oracle. `test_prog_attach_detach()` and `test_link_attach_detach()` cover ordering via `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_LINK`, and expected revision sequencing. `test_preorder_*()` adds `BPF_F_PREORDER`. `test_invalid_attach_detach()` enumerates rejected option combinations and bad relatives.

Dependencies/integration: uses `cgroup_mprog.skel.h` and cgroup helpers; attachment type under test is `BPF_CGROUP_GETSOCKOPT`.

Risks: codifies low-level control-plane contracts, especially revision increments and ordering rules. Any kernel-side policy tweak will show up here immediately.

Study notes: this is the best visible reference for how the new opts-based cgroup multi-prog APIs are intended to be used.
