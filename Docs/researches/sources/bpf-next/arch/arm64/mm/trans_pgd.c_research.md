# Research: sources/bpf-next/arch/arm64/mm/trans_pgd.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/trans_pgd.c`
- Purpose: builds transitional page tables for hibernate restore and kexec, plus one-off identity maps and copied EL2 vectors safe from overwrite during handoff.
- Important symbols/config: `trans_pgd_create_copy()`, recursive copy helpers `copy_p4d/pud/pmd/pte()`, `trans_pgd_idmap_page()`, and `trans_pgd_copy_el2_vectors()`. Leaf entries are rewritten with `*_mkwrite_novma()` and `*_mkvalid_k()` to ensure usable kernel mappings.
- Dependencies/integration: relies on caller-provided `trans_alloc_page` via `struct trans_pgd_info`, current kernel page tables (`pgd_offset_k()`), cache maintenance for copied vectors, and symbols from `trans_pgd-asm.S`.
- Risks/study notes: only the requested VA interval is copied, so callers must choose bounds carefully. `trans_pgd_idmap_page()` manually constructs the TTBR0 hierarchy bottom-up for addresses that may exceed what normal helpers can cover.
