# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup.c`
Purpose: cgroup-attached LSM policy tests with cgroup local storage. `socket_post_create` and `socket_bind` enforce AF_PACKET rules and sockopt behavior, `sk_alloc_security` denies AF_UNIX unless other major LSMs are present, and `inet_csk_clone` sets accepted-socket priority; all successful paths touch `cgroup_storage`. Study note: return conventions here follow cgroup LSM semantics, not regular LSM conventions.
