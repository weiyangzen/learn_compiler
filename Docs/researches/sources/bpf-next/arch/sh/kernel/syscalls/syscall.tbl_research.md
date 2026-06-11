# Research: sources/bpf-next/arch/sh/kernel/syscalls/syscall.tbl

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/syscalls/syscall.tbl`
- Purpose: authoritative SH syscall-number table; maps syscall numbers to ABI (`common`), public names, and entry symbols.
- Integration: drives generated UAPI numbering and `sys_call_table` contents, including SH-specific wrappers (`old_mmap`, `sys_sh_pipe`, `sys_sh_sync_file_range6`) and modern time64/syscall additions. Risk/study: this is the user-visible syscall ABI source of truth.
