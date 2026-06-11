# Research: sources/bpf-next/tools/testing/selftests/x86/unwind_vdso.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/unwind_vdso.c`
Purpose: validates unwind metadata for `AT_SYSINFO` / `__kernel_vsyscall` by single-stepping into the vDSO and unwinding back through the trap site. Important symbols: glibc-version guard, `_Unwind_Backtrace` callback `trace_fn`, `sysinfo`, `got_sysinfo`, `return_address`, and `sigtrap()` state machine. Dependencies/integration: depends on `helpers.h` TF helpers, `getauxval`, `dladdr`, libunwind ABI (`_Unwind_*`), and 32-bit register numbering. Risks/study notes: the test assumes syscall wrapper uses `AT_SYSINFO`; Debian/glibc issues are called out explicitly, and failures can reflect libc wrapper selection as much as vDSO unwind metadata.
