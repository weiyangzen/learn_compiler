# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_cgroup.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_cgroup.c`
- Purpose: functional test of `BPF_LSM_CGROUP` program attach/query/replace/link-update behavior plus runtime policy effects on socket operations.
- Important symbols/config: `query_prog_cnt()` queries attached programs and optionally filters by attach BTF function; `test_lsm_cgroup_functional()` attaches multiple programs (`socket_alloc`, `socket_clone`, `socket_post_create`, `socket_bind`) via both prog-attach and link APIs, exercises replacement, reuse across cgroups, and runtime socket policy counters in `.bss`.
- Dependencies/integration: depends on `lsm_cgroup*.skel.h`, cgroup helpers, vmlinux BTF, socket/network helpers, and BPF link/query APIs.
- Risks/study notes: mixes attach-topology assertions with functional networking assertions, so failures can come from many layers; strong file for studying BPF LSM cgroup attachment lifecycle and trampoline reuse.
