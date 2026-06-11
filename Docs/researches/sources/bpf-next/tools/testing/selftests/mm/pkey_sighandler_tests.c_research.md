# Research: sources/bpf-next/tools/testing/selftests/mm/pkey_sighandler_tests.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pkey_sighandler_tests.c`
Purpose: focused signal-handling tests for protection keys, especially alternate stacks and signal return when pkey 0 is disabled. Key flows are raw syscall helpers (`syscall_raw`, `clone_raw`), per-signal handlers, restrictive register builder `pkey_reg_restrictive_default()`, and five tests covering SIGSEGV delivery, inaccessible thread stacks, alternate-stack delivery with a nonzero pkey, PKRU preservation across `SIGUSR1`, and `sigreturn` with disabled pkey 0. Dependencies are `pkey-helpers.h`, pthread sync primitives, clone/tkill/sigaltstack syscalls, and arch-specific pkey register access. Study notes: the file avoids libc paths in critical sections because disabling pkey 0 can break PLT/libc accesses; it is more about signal-frame/kernel restore semantics than ordinary memory access faults.
