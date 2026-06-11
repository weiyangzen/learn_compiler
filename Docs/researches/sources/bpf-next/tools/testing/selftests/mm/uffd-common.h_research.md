# Research: sources/bpf-next/tools/testing/selftests/mm/uffd-common.h

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/uffd-common.h`
- Purpose: common ABI-facing header for userfaultfd selftests, collecting libc/kernel headers, error macros, shared structs, and function prototypes.
- Important symbols/config: `UFFD_FLAGS` defaults to `O_CLOEXEC | O_NONBLOCK | UFFD_USER_MODE_ONLY`; `struct uffd_global_test_opts` carries mappings, page geometry, pipefds, UFFD fd/flags, feature toggles, and synchronization state; `struct uffd_args`, `struct uffd_test_ops`, and `struct uffd_test_case_ops` define the pluggable test model.
- Dependencies/integration: includes `linux/userfaultfd.h`, `linux/mman.h`, `pthread.h`, `kselftest.h`, and `vm_util.h`; declares extern ops objects implemented in `uffd-common.c`.
- Risks/study notes: `_err`/`err` macros capture `errno` and terminate quickly, so callers assume invariant-preserving fatal errors; the layout assumptions behind `area_mutex()`/`area_count()` and the `TEST_*` memory-type constants are foundational to the rest of the suite.
