# Research: sources/bpf-next/arch/parisc/mm/ioremap.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/mm/ioremap.c`
PA-RISC `ioremap_prot()` wrapper with arch-specific address handling. It extends EISA ranges under `CONFIG_EISA`, rejects mappings into active normal RAM by checking `phys_addr < virt_to_phys(high_memory)` and requiring every page to be `PageReserved`, then delegates to `generic_ioremap_prot()`.

Dependencies are generic MM/IO APIs plus PA-RISC address conventions (`__va`, `virt_to_page`). Its integration role is enforcing safer device-memory remaps than the generic helper alone. Risk: the RAM exclusion logic depends on `PageReserved` classification, so any reserved-RAM edge cases are arch-policy sensitive.
