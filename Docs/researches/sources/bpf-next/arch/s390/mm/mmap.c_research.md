# Research: sources/bpf-next/arch/s390/mm/mmap.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/mmap.c`
- Purpose: s390 userspace mmap layout selection, address randomization, placement strategy, and `vm_flags -> pgprot_t` protection mapping.
- Important symbols: `arch_mmap_rnd()`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `arch_pick_mmap_layout()`, `setup_protection_map()`.
- Dependencies/config: generic VMA search/allocation helpers, hugepage alignment helpers, `STACK_TOP`, ASLR flags, and `check_asce_limit()`.
- Integration role: architecture policy layer for userspace virtual layout and page protections.
- Risks: `mmap_base()` must avoid overflow when stack rlimit approaches infinity; that is handled explicitly. Protection map allows shared writable+executable mappings (`PAGE_RWX`) for `VM_SHARED|VM_EXEC|VM_WRITE`, so security review should happen elsewhere.
- Study notes: hugepage file mappings get custom alignment and skip `align_offset = pgoff << PAGE_SHIFT`. Top-down allocation falls back to bottom-up on `-ENOMEM`.
