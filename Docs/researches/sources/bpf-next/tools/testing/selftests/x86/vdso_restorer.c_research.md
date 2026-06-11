# Research: sources/bpf-next/tools/testing/selftests/x86/vdso_restorer.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/vdso_restorer.c`
Purpose: 32-bit-only test that kernel-provided signal restorers still work when `sa_restorer == NULL`. Important symbols: open-coded `struct real_sigaction`, `handler_with_siginfo`, `handler_without_siginfo`, raw `SYS_rt_sigaction` and `SYS_sigaction` syscalls. Dependencies/integration: loads the vDSO with `dlopen` only to decide whether the environment is expected to support the feature. Risks/study notes: this is intentionally bypassing libc’s usual signal wrapper behavior; it checks an old ABI corner case modern glibc no longer exercises.
