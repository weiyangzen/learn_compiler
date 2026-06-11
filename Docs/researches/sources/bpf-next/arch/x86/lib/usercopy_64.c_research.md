# Research: sources/bpf-next/arch/x86/lib/usercopy_64.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/usercopy_64.c`
- Purpose: 64-bit cache-management helpers for persistent-memory-style writes and non-temporal user copies.
- Important symbols: `clean_cache_range()`, `arch_wb_cache_pmem()`, `copy_user_flushcache()`, `__memcpy_flushcache()`.
- Dependencies/integration: Gated by `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`; uses `clwb`, `copy_to_nontemporal()`, masked user access, and `boot_cpu_data.x86_clflush_size`.
- Risks/study notes: Alignment rules drive whether manual flushes are needed after non-temporal stores. This code mixes durability concerns with usercopy semantics, so cacheline boundaries are part of the functional contract.
