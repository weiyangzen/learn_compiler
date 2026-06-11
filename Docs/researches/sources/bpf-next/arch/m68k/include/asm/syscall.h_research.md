# Research: sources/bpf-next/arch/m68k/include/asm/syscall.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/syscall.h`
Purpose: generic syscall-tracing/introspection helpers for m68k register ABI. Key symbols: `syscall_get/set_nr`, `syscall_get_error`, `syscall_get/set_arguments`, `AUDIT_ARCH_M68K`. Integration/risk/study: confirms syscall number lives in `orig_d0` and remaining arguments are in `d1` onward.
