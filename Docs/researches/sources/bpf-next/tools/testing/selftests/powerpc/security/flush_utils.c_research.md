# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/flush_utils.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/flush_utils.c`
Purpose: shared support for L1D-flush mitigation tests. It provides cacheline touch loops (`syscall_loop`, `syscall_loop_uaccess`) and `set_dscr()` with a SIGILL workaround for systems where user DSCR writes trap. Dependencies: `reg.h`, `utils.h`, PowerPC inline SPR access, and `ucontext_t` register macros. Integration role: normalizes cache-touch workload and DSCR management across `rfi_flush`, `entry_flush`, and `uaccess_flush`. Risks/study notes: the SIGILL handler pattern-matches one specific `mtspr` encoding and skips it by incrementing NIA, which is clever but brittle; `load()` is intentionally raw and unguarded to maximize cache-effect determinism.
