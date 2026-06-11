# Research: sources/bpf-next/mm/nommu.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/nommu.c`
Purpose: NOMMU replacement for core `mm` behaviors. It implements `mmap`/`munmap`/`mremap`/`brk`/remote access for systems without virtual memory, and degrades or stubs VM features that rely on page-table-backed remapping.

Important symbols/configuration:
- Global NOMMU region state: `nommu_region_tree`, `nommu_region_sem`, `vm_region_jar`, `mmap_pages_allocated`.
- Allocation wrappers collapse `vmalloc*`/`vzalloc*` into `kmalloc`/`krealloc`-style behavior: `__vmalloc_noprof()`, `vmalloc_user_noprof()`, `vmalloc_to_page()`.
- Unsupported MMU-style APIs hard-fail or stub: `vmap()`, `vunmap()`, `vm_map_ram()`, `vm_unmap_ram()`, `free_vm_area()`, `filemap_fault()`, `filemap_map_pages()`.
- Mapping validation path: `validate_mmap_request()` -> `determine_vm_flags()` -> `do_mmap_shared_file()` / `do_mmap_private()` -> `do_mmap()`.
- VMA/range management uses maple tree iterators (`VMA_ITERATOR`, `vma_iter_*`) plus an RB tree for shareable `vm_region`s.
- Config-sensitive pieces: `CONFIG_DEBUG_NOMMU_REGIONS`, `CONFIG_BPF_SYSCALL`, `CONFIG_MMAP_ALLOW_UNINITIALIZED`, `__ARCH_WANT_SYS_OLD_MMAP`.

Dependencies/integration role:
- Integrates with file ops (`mmap_capabilities`, `get_unmapped_area`, `mmap_file()`), LSM (`security_mmap_addr()`), address_space interval trees, icache maintenance, and mm syscalls.
- Shared mappings depend on filesystem/driver support; private mappings often fall back to copied memory via `alloc_pages_exact()` plus `kernel_read()`.
- Remote memory helpers (`access_remote_vm()`, `copy_remote_vm_str()`) are used by tracing/BPF/debug-style cross-process inspection on NOMMU.

Risks:
- Many VM APIs are deliberately unavailable; callers assuming MMU semantics will hit `BUG()` or `-EINVAL`.
- Sharing logic is subtle: overlap checks in `do_mmap()` distinguish exact/subset sharing versus driver-managed direct mappings.
- `do_mmap_private()` may allocate trimmed page ranges (`sysctl_nr_trim_pages`) and stores backing state in `vm_region`; lifetime and free path rely on `vm_usage`.
- `do_munmap()` only supports limited partial unmap behavior, especially forbidding splits for file-backed mappings.
- `__copy_remote_vm_str()` uses direct `strscpy()` from target address after VMA checks; behavior relies on NOMMU direct accessibility.

Study notes:
- Read `validate_mmap_request()`, `do_mmap()`, `split_vma()`, `do_munmap()`, and `nommu_shrink_inode_mappings()` together; they define the practical NOMMU mapping model.
- The file’s core abstraction is “VMA metadata over physically/directly accessible memory,” not true virtual remapping.
