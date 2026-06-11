# Research: sources/bpf-next/tools/testing/selftests/mm/pagemap_ioctl.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pagemap_ioctl.c`
Purpose: large kselftest for `PAGEMAP_SCAN` on `/proc/self/pagemap`, especially soft-dirty/write-tracking, `walk_end`, hugepage/hugetlb cases, `userfaultfd` write-protect integration, and concurrent reset/read behavior. Key helpers are `pagemap_ioctl()`, `pagemap_ioc()` (captures `walk_end`), `wp_init()/wp_addr_range()/wp_free()` for UFFD-WP setup, and reusable suites like `base_tests()`, `sanity_tests_sd()`, `hpage_unit_tests()`, `transact_test()`, `zeropfn_tests()`. Dependencies are `vm_util.h`, `kselftest.h`, `linux/fs.h` pagemap scan ABI, `linux/userfaultfd.h`, SysV SHM, `memfd_create()`, and THP/hugetlb facilities; `main()` wires 117 planned assertions and many mapping types. Risks/study notes: the file is effectively ABI coverage for pagemap scan semantics, but it is environment-sensitive; `mprotect_tests()` shadows `pagemap_fd` with a local FD that the wrappers do not use, which looks like dead/leaked state and is worth checking if intentional.
