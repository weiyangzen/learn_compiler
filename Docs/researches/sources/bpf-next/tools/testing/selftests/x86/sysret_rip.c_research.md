# Research: sources/bpf-next/tools/testing/selftests/x86/sysret_rip.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/sysret_rip.c`
Purpose: tests that kernel syscall return logic avoids unsafe `SYSRET` to noncanonical RIP values, both via sigreturn and via fallthrough from a syscall trampoline. Important symbols: `sigusr1`, `sigsegv_for_sigreturn_test`, `sigsegv_for_fallthrough`, `test_sigreturn_to()`, `test_syscall_fallthrough_to()`, and external `test_syscall_ins()` / `test_page`. Dependencies/integration: depends on 64-bit-specific register fields, `mremap(MREMAP_FIXED)` to relocate a test page, and `helpers.h` signal helpers. Risks/study notes: this targets Intel SYSRET pitfalls; the core invariant is that bad RIP should fault in a controlled way, not crash the kernel.
