# Research: sources/bpf-next/tools/testing/selftests/iommu/iommufd_fail_nth.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/iommu/iommufd_fail_nth.c`
- Purpose: failure-injection “kernel integrity” tests for IOMMUFD; sweeps allocator failure sites to look for WARN/OOPS/sanitizer splats during cleanup/error handling rather than functional correctness.
- Important symbols: constructor `setup_fault_injection()`, state machine `fail_nth_first()`, `fail_nth_next()`, `__fail_nth_enable()`, macro `TEST_FAIL_NTH`, fixture `basic_fail_nth`.
- Dependencies/config: requires debugfs fail injection knobs under `/sys/kernel/debug/fail*` and per-task `/proc/self/task/<pid>/fail-nth`; also depends on `iommufd_utils.h` and the same selftest mock ioctl interface as `iommufd.c`.
- Integration role: wraps normal ioctl sequences (IOAS map/copy/unmap, domain attach, access RW/pin, device/viommu/pasid flows) and reruns them with progressively injected allocation failures to validate unwind paths.
- Risks: hard-coded iteration cap `1000` may age badly as kernel call chains change; constructor permanently mutates system fault-injection settings for the process lifetime; test success assumes fault injection is present and operational.
- Study notes: the core abstraction is `TEST_FAIL_NTH`, which runs once cleanly, then repeatedly tears down/rebuilds the fixture while incrementing the fail index.
