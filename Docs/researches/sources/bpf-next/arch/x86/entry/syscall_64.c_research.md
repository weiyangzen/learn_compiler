# Research: sources/bpf-next/arch/x86/entry/syscall_64.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/syscall_64.c`
- Purpose and key symbols: 64-bit and x32 syscall dispatch; generated declarations from `syscalls_64.h`/`syscalls_x32.h`, dispatchers `x64_sys_call` and `x32_sys_call`, per-ABI helpers `do_syscall_x64`/`do_syscall_x32`, and top-level `do_syscall_64`.
- Dependencies, integration, risks, study notes: called from `entry_SYSCALL_64` and FRED `EVENT_TYPE_OTHER`; integrates with generic syscall entry/exit work and uses `array_index_nospec` for dispatch hardening; key study point is SYSRET eligibility logic (`RCX/R11`, segments, canonical RIP, `RF/TF`), since it defines when assembly takes the fast exit.
