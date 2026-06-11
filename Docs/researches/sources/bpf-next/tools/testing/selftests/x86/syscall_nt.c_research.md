# Research: sources/bpf-next/tools/testing/selftests/x86/syscall_nt.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/syscall_nt.c`
Purpose: verifies syscalls work with unusual EFLAGS bits set, especially `NT`, `AC`, `TF`, and `DF`, and that those bits remain set across the syscall boundary. Important symbols: `do_it()`, `sigtrap()` placeholder, `X86_EFLAGS_*` use through `helpers.h`. Dependencies/integration: uses libc `syscall(SYS_getpid)` plus direct EFLAGS manipulation; TF cases force IRET-based returns on many paths. Risks/study notes: the test is explicitly probing obscure ABI compatibility; failures indicate kernel flag-save/restore problems, not application misuse.
