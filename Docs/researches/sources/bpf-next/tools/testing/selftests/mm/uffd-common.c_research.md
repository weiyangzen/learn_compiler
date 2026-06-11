# Research: sources/bpf-next/tools/testing/selftests/mm/uffd-common.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/uffd-common.c`
- Purpose: shared userfaultfd selftest runtime for memory setup, fault handling, polling, and cleanup across anon/shmem/hugetlb cases. Core globals are `uffd_test_ops` and `uffd_test_case_ops`, which act as strategy tables selected by callers.
- Important symbols: `area_mutex()`/`area_count()` define the per-page test layout; `uffd_mem_fd_create()` builds backing memfds; `anon_*`, `shmem_*`, `hugetlb_*` implement allocation/release/alias policies; `uffd_test_ctx_init()` and `uffd_test_ctx_clear()` own lifecycle; `uffd_handle_page_fault()`, `uffd_poll_thread()`, `__copy_page()`, `move_page()`, `wp_range()`, `continue_range()` drive UFFD ioctls and event handling.
- Dependencies/integration: uses `uffd-common.h`, `vm_util.h`, `pthread`, `poll`, `mmap`, `madvise`, `memfd_create`, `ioctl(UFFDIO_*)`, and helper wrappers `uffd_register()`/`uffd_unregister()` from `vm_util.c`. Higher-level tests (`uffd-stress.c`, `uffd-unit-tests.c`, `uffd-wp-mremap.c`) build on this file.
- Risks/study notes: many paths exit hard via `err()`, so failures are fatal rather than recoverable; alias mappings are critical for minor-fault and shmem/hugetlb behavior; comments document subtle THP/VMA merge races and deliberate `-EEXIST` retry/error-path coverage, which are key to understanding why release/retry logic looks redundant.
