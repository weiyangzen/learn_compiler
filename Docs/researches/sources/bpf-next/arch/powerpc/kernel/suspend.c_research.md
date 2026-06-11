# Research: sources/bpf-next/arch/powerpc/kernel/suspend.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/suspend.c`
- Purpose: minimal suspend helper for marking “nosave” PFNs.
- Important symbols/config: `pfn_is_nosave()`, linker symbols `__nosave_begin`/`__nosave_end`.
- Dependencies: page/section macros (`__pa`, `PAGE_SHIFT`, `PAGE_ALIGN`).
- Integration role: power management code consults this to avoid saving pages in the `.nosave` section across suspend/hibernate.
- Risks: correctness is entirely tied to linker section placement.
- Study notes: simple but ABI-relevant to hibernation image composition.
