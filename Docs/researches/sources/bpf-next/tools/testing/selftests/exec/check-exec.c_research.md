# Research: sources/bpf-next/tools/testing/selftests/exec/check-exec.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/check-exec.c`
Purpose: direct C harness for `execveat(..., AT_EXECVE_CHECK)` and `PR_SET_SECUREBITS` behavior, covering file-vs-interactive restrictions, mount/file execute permission combinations, non-regular objects, and lock semantics. Important symbols: `sys_execveat()` raw syscall wrapper; `drop_privileges()` strips caps and sets `SECBIT_NOROOT`; `access` fixture builds tmpfs-backed regular/dir/device/fifo/memfd/pipe/socket cases; `secbits` fixture validates setting and locking `SECBIT_EXEC_RESTRICT_FILE` and `SECBIT_EXEC_DENY_INTERACTIVE`. Dependencies: newish kernel support for `AT_EXECVE_CHECK`, securebits headers, libcap, kselftest harness. Integration role: ABI-level verification of the exec restriction feature exposed to userspace. Risks/study notes: uses `vfork()` in the `CHILD` macro and depends on precise privilege semantics; memfd execute checks intentionally ignore mount flags.
