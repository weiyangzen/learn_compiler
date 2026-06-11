# Research: sources/bpf-next/tools/testing/selftests/mm/uffd-unit-tests.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/uffd-unit-tests.c`
- Purpose: targeted userfaultfd feature/ABI regression suite covering API negotiation, write-protect inheritance, minor faults, event delivery, poison/move/zeropage ioctls, mmap-change races, and registration ioctl bitmasks.
- Important symbols/config: `mem_types[]` enumerates anon/shmem/hugetlb variants; `uffd_tests[]` is the central manifest binding test names to handlers, memory targets, required `UFFD_FEATURE_*` bits, and optional allocation hooks; helpers like `pagemap_test_fork()`, `uffd_minor_test_common()`, `uffd_move_test_common()`, and `uffd_mmap_changing_test()` encode the nuanced scenarios.
- Dependencies/integration: combines `uffd-common.*`, `vm_util.*`, kernel `gup_test` debug ABI, `pagemap`, `madvise`, `fork`, signal handling, and kselftest counters. `main()` iterates every test across compatible memory types and initializes `uffd_test_ops`/`uffd_test_case_ops` per case.
- Risks/study notes: many tests are feature-gated and intentionally skip on old kernels or missing debug facilities; several checks validate kernel-side error propagation (`-EAGAIN`, `-EEXIST`) rather than success paths, so the negative assertions are part of the API contract.
