# Research: sources/bpf-next/kernel/sys_ni.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/sys_ni.c`
- Purpose: fallback syscall table glue for unimplemented syscalls, mapping them to `sys_ni_syscall()` returning `-ENOSYS`.
- Important symbols: `sys_ni_syscall()`, `COND_SYSCALL`, `COND_SYSCALL_COMPAT`, and the long manifest-ordered list of optional syscall entries.
- Dependencies/config: optionally uses arch syscall wrapper overrides via `<asm/syscall_wrapper.h>`; comments say ordering matches `include/uapi/asm-generic/unistd.h` before arch/obsolete additions.
- Integration role: build-time weak/conditional wiring so missing syscall implementations still have stable ABI slots.
- Risks: list order is ABI-sensitive; missing or misordered `COND_SYSCALL*` entries would break syscall numbering expectations.
- Study notes: this file is effectively syscall registration metadata expressed in C macros, not business logic.
