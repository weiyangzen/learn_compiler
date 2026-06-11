# Research: sources/bpf-next/arch/x86/entry/syscalls/syscall_32.tbl

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/syscalls/syscall_32.tbl`
- Purpose and key symbols: authoritative 32-bit syscall-number table; each row encodes number, ABI (`i386`), public name, kernel entry point, optional compat entry, and optional `noreturn`.
- Dependencies, integration, risks, study notes: consumed by the generation scripts to build `unistd_32.h`, `syscalls_32.h`, and IA32-prefixed variants; ABI stability is the critical risk, and visible patterns include legacy holes, old 16-bit UID/GID forms, time32/time64 transitions, and explicit compat shims.
