# Research: sources/bpf-next/arch/x86/entry/syscalls/syscall_64.tbl

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/syscalls/syscall_64.tbl`
- Purpose and key symbols: authoritative 64-bit/x32 syscall-number table; rows distinguish `common`, `64`, and `x32` ABIs and point to native or compat entry symbols, with a reserved legacy x32 range `512-547`.
- Dependencies, integration, risks, study notes: drives generation of `unistd_64.h`, `unistd_x32.h`, `syscalls_64.h`, and `syscalls_x32.h`; study the ABI partitioning rules and comments around forbidden numbering ranges, because numbering here is the user-visible contract.
