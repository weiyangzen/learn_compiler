# Research: sources/bpf-next/arch/sh/kernel/sys_sh32.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/sys_sh32.c`
- Purpose: SH32 syscall calling-sequence adapters: `sys_sh_pipe`, `sys_pread_wrapper`, `sys_pwrite_wrapper`, `sys_fadvise64_64_wrapper`, and `sh_sync_file_range6`.
- Integration: pure ABI glue between SH register conventions and generic kernel helpers. Risk/study: endian-sensitive 64-bit argument reconstruction is explicit in `sys_fadvise64_64_wrapper`.
