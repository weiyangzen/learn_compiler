# Research: sources/bpf-next/tools/testing/selftests/mm/hugetlb-soft-offline.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-soft-offline.c`
- Purpose: verify `MADV_SOFT_OFFLINE` behavior on hugetlb pages when `/proc/sys/vm/enable_soft_offline` is enabled vs disabled.
- Important symbols/config: `do_soft_offline()` allocates and soft-offlines a base page inside a hugepage mapping; `set_enable_soft_offline()` and `read_nr_hugepages()` use shell `popen()` to manipulate/read sysctls and hugetlb counts; expected errno is `0` or `EOPNOTSUPP`.
- Dependencies: `kselftest.h`, hugetlb memfd, `/proc/sys/vm/enable_soft_offline`, `/sys/kernel/mm/hugepages/.../nr_hugepages`.
- Integration role: connects hugetlb page health/offline policy with observable hugepage pool accounting.
- Risks: modifies global system knobs; uses shell commands instead of direct file I/O; tests are disruptive and require suitable permissions/environment.
- Study notes: the key assertion is not only syscall return behavior but pool-size decrement when soft-offlining is enabled.
