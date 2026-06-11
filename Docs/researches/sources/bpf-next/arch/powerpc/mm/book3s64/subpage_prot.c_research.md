# Research: sources/bpf-next/arch/powerpc/mm/book3s64/subpage_prot.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/subpage_prot.c`
- Purpose: implements hash-MMU subpage protection (`subpage_prot` syscall), storing 2-bit access restrictions per 4K subpage inside 64K pages.
- Important symbols/config: `subpage_prot_free()`, `subpage_prot_clear()`, `SYSCALL_DEFINE3(subpage_prot, ...)`, `hpte_flush_range()`, `subpage_mark_vma_nohuge()`. Disabled under radix with `-ENOENT`.
- Dependencies/integration: uses `mm->context.hash_context->spt`, page-table walks/updates, hugepage splitting (`CONFIG_TRANSPARENT_HUGEPAGE`), and segment demotion via `demote_segment_4k()`.
- Risks: the syscall drops and retakes `mmap_lock` around `copy_from_user()`, so table allocation/state updates must already be stable. It also forces `VM_NOHUGEPAGE`, which changes later VMA behavior.
- Study notes: this is legacy hash-only machinery; most current radix systems will never exercise it, but it still affects mm-context teardown.
