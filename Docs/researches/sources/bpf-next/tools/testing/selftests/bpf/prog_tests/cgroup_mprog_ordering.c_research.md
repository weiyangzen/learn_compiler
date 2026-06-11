# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_ordering.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_ordering.c`
Purpose: focused regression test for relative ordering semantics when attaching multiple parent-level cgroup programs, including the `relative_fd` path.

Important symbols/configuration: `run_getsockopt_test()` attaches `parent` then `parent_2` with `BPF_F_BEFORE`, optionally using `opts.relative_fd = prog_p_fd`, triggers `getsockopt(IP_TOS)`, and expects BSS `result[0] == 4 && result[1] == 3`.

Dependencies/integration: uses `cgroup_preorder.skel.h`, cgroup helpers, and a live TCP socket.

Risks: narrow but exact; assumes hidden BPF programs append ordered markers into `result`.

Study notes: complements `cgroup_preorder.c` by isolating parent-only ordering and relative-fd handling.
