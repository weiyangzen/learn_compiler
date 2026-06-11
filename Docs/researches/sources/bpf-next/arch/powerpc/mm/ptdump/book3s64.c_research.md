# Research: sources/bpf-next/arch/powerpc/mm/ptdump/book3s64.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/book3s64.c`
Book3S64-specific flag decoder for ptdump. The `flag_array` includes privilege, read/write/exec, PTE-vs-leaf, presence, HPTE/hash state, dirty/accessed, WIMG-like attributes, and some page-size-dependent fields (`H_PAGE_COMBO`, `H_PAGE_4K_PFN`, or `H_PAGE_F_GIX`/`H_PAGE_F_SECOND`).

Integration role is formatting only, but it is tailored to hash-era Book3S64 bit semantics rather than nohash/radix ones. Study note: the same `pg_level[]` abstraction is reused across all levels, so unusual leaf-at-upper-level cases still print with the same flag schema.
