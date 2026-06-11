# Research: sources/bpf-next/tools/testing/selftests/mm/mlock2-tests.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mlock2-tests.c`
- Purpose/integration: targeted functional tests for `mlock2`, `mlockall`, `munlock`, `MLOCK_ONFAULT`, and VMA split/merge behavior visible in `/proc/self/maps` and `/proc/self/smaps`.
- Key points: `get_vm_area()` tracks VMA boundaries, `is_vmflag_set()` / `get_value_for_name()` parse smaps fields, and helpers like `lock_check()` / `is_vma_lock_on_fault()` distinguish fully locked vs lock-on-fault VMAs; dependencies are `mlock2.h`, procfs text layout, and standard mlock APIs; risks/study notes: these tests are parser-heavy and thus brittle to procfs formatting changes.
