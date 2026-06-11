# Research: sources/bpf-next/arch/arm64/kernel/sys32.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/sys32.c`
Purpose: 32-bit compat syscall wrappers and compat syscall table generation. Important logic includes the ARM/OABI `statfs64` size fixup, `aarch32_mmap2` 4K-unit offset validation/shifting, endian-aware `arg_u32p`/`arg_u64` helpers, and wrappers for 64-bit-offset syscalls such as `pread64`, `truncate64`, `readahead`, and `fallocate`. Dependencies are compat types, `ksys_*`/`kcompat_sys_*` helpers, and `asm/syscall_table_32.h` for table population. Risks center on ABI packing: the hi/lo 32-bit argument order depends on endianness, and the preserved old-ABI `statfs64` quirk is intentional compatibility debt.
