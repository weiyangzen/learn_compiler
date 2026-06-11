# Research: sources/bpf-next/mm/mseal.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mseal.c`
- Purpose: `mseal()` syscall implementation that marks a contiguous mapped range as sealed against later destructive VMA metadata changes.
- Important symbols/config: `range_contains_unmapped()`, `mseal_apply()`, `do_mseal()`. No feature gating is visible in this file; sealing is represented by `VMA_SEALED_BIT`.
- Key dependencies: VMA iteration and modification (`vma_modify_flags()`), `mmap_write_lock`, `untagged_addr()`, VMA write-start helpers.
- Integration role: purely VMA-metadata level. It validates that the requested range has no holes, then splits/updates VMAs as needed to set the sealed flag over exactly `[start, end)`.
- Risks: hole detection is intentionally strict; partial ranges force VMA splitting, so failure can still arise from merge/split/max-VMA constraints. The actual enforcement of sealing is not in this file; callers must look elsewhere for operations that reject sealed VMAs.
- Study notes: pair this file with checks in other mm syscalls like `mprotect`/`mremap`/`munmap` paths where `vma_is_sealed()` or equivalent gating appears.
