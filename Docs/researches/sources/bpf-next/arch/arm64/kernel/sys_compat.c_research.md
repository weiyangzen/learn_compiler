# Research: sources/bpf-next/arch/arm64/kernel/sys_compat.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/sys_compat.c`
Purpose: handles ARM-specific compat syscalls that are outside the normal compat table. Core logic is `compat_arm_syscall()`, which implements `__ARM_NR_compat_cacheflush` via `do_compat_cache_op()` and `__ARM_NR_compat_set_tls` by updating `current->thread.uw.tp_value` and `TPIDRRO_EL0`; unknown calls in the reserved compat range return `-ENOSYS`, otherwise the task gets `SIGILL`. Dependencies are cache/TLB maintenance helpers, `ARM64_WORKAROUND_1542419`, signal delivery, and compat register decoding. Risks: cacheflush walks user memory a page at a time and can yield/reschedule, and the distinction between reserved compat-call ranges and true bad syscalls changes userspace-visible failure mode.
