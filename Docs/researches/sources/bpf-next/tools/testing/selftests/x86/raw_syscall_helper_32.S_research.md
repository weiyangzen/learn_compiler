# Research: sources/bpf-next/tools/testing/selftests/x86/raw_syscall_helper_32.S

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/raw_syscall_helper_32.S`
Purpose: 32-bit assembly helper that loads a synthetic syscall register frame, invokes a supplied entry stub, then writes final registers back into `struct syscall_args32`. Important symbols: `sys32_helper`, `int80_and_ret`; register save/restore explicitly preserves caller state while capturing `%eax..%ebp`. Dependencies/integration: paired with `ptrace_syscall.c` and other 32-bit raw-syscall tests; assumes the C struct layout matches the hardcoded offsets. Risks/study notes: this is ABI-sensitive hand assembly, especially stack-offset calculations after pushes and the function-pointer call slot; any struct layout drift or calling-convention mismatch breaks tests silently.
