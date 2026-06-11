# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_preorder.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_preorder.c`
Four trivial cgroup getsockopt programs (`child`, `child_2`, `parent`, `parent_2`) that append marker bytes into `result[]`. Integration role is verifying execution order across cgroup hierarchy/program attachment preorder.
