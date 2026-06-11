# Research: sources/bpf-next/arch/powerpc/lib/pmem.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/pmem.c`
Persistent-memory cache maintenance helpers and flushcache copy APIs for PowerPC. The exported functions are `arch_wb_cache_pmem()`, `arch_invalidate_pmem()`, `copy_from_user_flushcache()`, and `memcpy_flushcache()`, backed by `PPC_DCBSTPS` / `PPC_DCBFPS` loops when `CPU_FTR_ARCH_207S` is present. Integration is with libnvdimm and uaccess; visible risk is that `copy_from_user_flushcache()` cleans the full requested destination range even if `__copy_from_user()` leaves `not_copied` bytes.
