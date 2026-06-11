# Research: sources/bpf-next/tools/testing/selftests/rseq/syscall_errors_test.c

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/syscall_errors_test.c`
- Purpose: direct negative/positive testing of the raw `rseq` syscall’s errno contracts.
- Important symbols: local `sys_rseq()`, `global_rseq = rseq_get_abi()`, and explicit checks for `EINVAL`, `EFAULT`, `EBUSY`, `EPERM`.
- Dependencies/integration: uses `rseq.h` for `rseq_available()`, `rseq_get_abi()`, ABI flags, and `RSEQ_SIG`. Intended to run with glibc auto-registration disabled via wrapper.
- Risks: `EFAULT` case is guarded to avoid unreliable address-space behavior on 32-bit userspace / some alternate-address-space architectures. Uses `strerrorname_np`, so libc support matters.
- Study notes: compact but valuable for syscall contract coverage; shows registration/unregistration lifecycle independently of the higher-level helper library.
