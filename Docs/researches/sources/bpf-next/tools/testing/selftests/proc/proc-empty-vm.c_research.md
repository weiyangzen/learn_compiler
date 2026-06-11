# Research: sources/bpf-next/tools/testing/selftests/proc/proc-empty-vm.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-empty-vm.c`
- Purpose: x86-only selftest for `/proc/$pid/{maps,numa_maps,smaps,smaps_rollup,statm}` when a trace-stopped child has effectively unmapped its entire userspace VM.
- Important symbols: `protection_key_support()` probes `pkey_alloc/pkey_free`; `vsyscall()` classifies the immutable vsyscall mapping into 3 modes and selects expected golden strings; `test_proc_pid_*()` functions validate exact procfs output.
- Dependencies/integration: uses `ptrace(PTRACE_TRACEME)`, `munmap()`, `/proc`, optional `CONFIG_NUMA` and `CONFIG_PROC_PAGE_MONITOR`, and x86 syscall numbers for pkeys. On unsupported arch it returns `4` (kselftest skip).
- Risks/study notes: timing is intentionally shaky (`sleep(1)` TODO notes lack of reliable completion signal); many checks are exact-string ABI assertions, so procfs formatting changes can break the test even if semantics stay correct.
