# Research: sources/bpf-next/tools/testing/selftests/x86/test_shadow_stack.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/test_shadow_stack.c`
Purpose: broad CET shadow-stack userspace selftest covering enable/disable, WRSS, pivoting, faulting, GUP/COW, `mprotect`, `userfaultfd`, guard gaps, ptrace regset ABI, 32-bit signal behavior, and uretprobe interaction. Important symbols/config: fallback ABI constants (`__NR_map_shadow_stack`, `ARCH_SHSTK_*`, `NT_X86_SHSTK`), helpers `write_shstk()`, `get_ssp()`, `ARCH_PRCTL()` macro, and many focused tests like `test_shstk_pivot()`, `test_gup()`, `test_ptrace()`, `test_uretprobe()`. Dependencies/integration: mixes syscalls, signal recovery, pthreads, `/proc/self/mem`, perf uprobes, userfaultfd, and mixed-bitness signal ABI via `sigaction32`; intentionally avoids glibc shadow-stack dependence. Risks/study notes: this is extremely feature- and kernel-config-sensitive; several paths disable shadow stack before `siglongjmp()` because old libc may not cope, and many helpers assume WRSS/CET-capable toolchains/CPUs.
