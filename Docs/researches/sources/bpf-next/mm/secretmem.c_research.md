# Research: sources/bpf-next/mm/secretmem.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/secretmem.c`
- Purpose: implementation of secret memory via `memfd_secret(2)` and a dedicated pseudo-filesystem/file type whose pages are removed from the direct map.
- Important symbols/config: feature toggle `secretmem_enable`, usage count `secretmem_users`, fault handler `secretmem_fault()`, VMA setup `secretmem_mmap_prepare()`, file/inode ops (`secretmem_fops`, `secretmem_iops`), address_space ops `secretmem_aops`, syscall `memfd_secret`, and filesystem init `secretmem_init()`.
- Dependencies: pseudo-fs/mount infrastructure, memfd/anon inode helpers, page cache folios, direct-map manipulation (`set_direct_map_invalid_noflush`, `set_direct_map_default_noflush`), TLB flushing, mlock policy (`VMA_LOCKED`), unevictable mappings.
- Integration role: creates sealed-like anonymous files backed by folios that are inaccessible through the kernel direct map, faulted in on demand, mlocked, excluded from dumps, and prevented from migration.
- Risks/study notes: fault path allocates a zeroed folio, invalidates its direct map, inserts it into page cache, then flushes kernel TLBs. `secretmem_setattr()` forbids resizing once size is nonzero. `secretmem_migrate_folio()` always returns `-EBUSY`, so these pages are intentionally sticky. The security property here depends on `can_set_direct_map()` support and on restoring the direct map during folio free.
