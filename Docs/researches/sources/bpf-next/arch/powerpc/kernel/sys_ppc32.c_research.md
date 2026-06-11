# Research: sources/bpf-next/arch/powerpc/kernel/sys_ppc32.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/sys_ppc32.c`
- Purpose: implements 32-bit PowerPC syscall entry points whose 64-bit arguments are packed in PPC-specific register pair layouts.
- Important symbols/config: `ppc_pread64`, `ppc_pwrite64`, `ppc_readahead`, `ppc_truncate64`, `ppc_ftruncate64`, `ppc32_fadvise64`, `ppc_sync_file_range2`, and PPC32-only `ppc_fallocate`. `PPC32_SYSCALL_DEFINE*` maps to compat or native macros depending on build.
- Dependencies: generic `ksys_*` helpers plus `merge_64()` to reconstruct split high/low halves.
- Integration role: syscall table entries in `syscall.tbl` use these wrappers for ABI compatibility where generic compat wrappers cannot express PPC register pairing rules.
- Risks: the dummy `reg4`/`reg6` placeholders show ABI padding requirements; removing or reordering them would break userspace.
- Study notes: this file is specifically about calling convention quirks, not syscall semantics.
