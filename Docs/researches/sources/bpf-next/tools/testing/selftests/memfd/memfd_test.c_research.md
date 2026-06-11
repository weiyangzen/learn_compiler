# Research: sources/bpf-next/tools/testing/selftests/memfd/memfd_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/memfd_test.c`
Purpose: broad memfd ABI and semantics test suite covering creation flags, sealing, exec/noexec modes, sysctl inheritance, sharing behavior, and hugetlb variants.

Important symbols/configuration: many `mfd_assert_*`/`mfd_fail_*` helpers; custom `F_SEAL_EXEC`, `F_WX_SEALS`, `MFD_NOEXEC_SEAL`; sysctl helpers for `/proc/sys/vm/memfd_noexec`; namespace/thread helpers via `clone()` and SysV semaphores; major test groups include `test_create`, `test_basic`, seal variants, exec/noexec, sysctl simple/nested, and share tests via dup/mmap/open/fork.

Dependencies: raw memfd syscall, seals via `fcntl`, `mmap`, `fallocate`, pid namespaces, SysV semaphores, optional hugetlb mode.

Integration role: primary exhaustive userspace validation for memfd behavior, especially newer exec/noexec policy and inheritance semantics.

Risks: some checks appear wrong or fragile, notably `mfd_fail_write()` compares `write()` return value to `-EPERM` instead of checking `-1`/`errno`; several helpers abort immediately rather than emitting structured kselftest counts; namespace/sysctl tests require kernel support and significant privilege.

Study notes: this file documents expected semantics exceptionally well through test decomposition, especially around `memfd_noexec` effective policy across nested PID namespaces.
