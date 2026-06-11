# Research: sources/bpf-next/mm/mmap.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mmap.c`
- Purpose: core VMA lifecycle and user mapping entrypoints for `brk`, `mmap`, `munmap`, special mappings, address selection, stack growth, `dup_mmap()`, and `exit_mmap()`. This is the main glue between syscall-facing VM policy and lower-level VMA/page-table helpers.
- Important symbols/config: `do_mmap()`, `ksys_mmap_pgoff()`, `__get_unmapped_area()`, `generic_get_unmapped_area[_topdown]()`, `find_vma*()`, `expand_stack*()`, `exit_mmap()`, `dup_mmap()`, `_install_special_mapping()`. Tunables include `ignore_rlimit_data`, `stack_guard_gap`, `sysctl_max_map_count`, `sysctl_legacy_va_layout`, `mmap_rnd_bits`, `mmap_rnd_compat_bits`.
- Key dependencies: `mmap_lock`; Maple Tree VMA storage (`mm->mm_mt`, `mt_find`, VMA iterators); security hooks (`security_mmap_addr`, `security_vm_enough_memory_mm`); userfaultfd unmap tracking; hugetlb/shmem helpers; MMU notifier release; perf/KSM/khugepaged hooks; arch hooks like `arch_mmap_check()`, `arch_get_mmap_base/end()`.
- Integration role: validates mapping parameters, derives `vm_flags`, chooses address placement, enforces RLIMIT/overcommit/locking policy, hands actual install/remove work to helpers like `mmap_region()`, `do_vmi_munmap()`, `do_brk_flags()`, `free_pgtables()`. `exit_mmap()` and `dup_mmap()` are process teardown/fork critical paths.
- Risks: many lock-transition paths (`mmap_write_unlock` before populate/userfaultfd completion), subtle accounting (`VM_ACCOUNT`, `locked_vm`, `total_vm`), MAP flag semantics (`MAP_SHARED_VALIDATE`, `MAP_FIXED_NOREPLACE`, `MAP_DROPPABLE`), and VMA invalidation after merge/split. `dup_mmap()` has partial-failure cleanup that must stay in sync with Maple Tree duplication.
- Study notes: follow the control flow `SYSCALL_DEFINE6(mmap_pgoff)` -> `ksys_mmap_pgoff()` -> `vm_mmap_pgoff()`/`do_mmap()` -> `mmap_region()`. For teardown, compare `exit_mmap()` ordering with `mmu_notifier_release()`, `unmap_vmas()`, `free_pgtables()`, and VMA destruction.
