# Research: sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-syscall.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-syscall.S`
- Purpose: embeds the linked vDSO binary into the kernel image as init data.
- Important symbols: `vsyscall_trapa_start`/`vsyscall_trapa_end` bracket the `.incbin` of `vsyscall-trapa.so`.
- Dependencies/integration: `vsyscall.c` copies this byte range into an allocated page at boot.
- Risks/study notes: path and binary naming are hardwired; mismatch with Makefile outputs breaks runtime vDSO setup.
