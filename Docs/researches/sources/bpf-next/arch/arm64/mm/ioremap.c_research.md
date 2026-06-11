# Research: sources/bpf-next/arch/arm64/mm/ioremap.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/ioremap.c`
- Purpose: arm64-specific `ioremap` policy wrapper that rejects RAM mappings, enforces `PHYS_MASK`, and optionally lets a platform hook rewrite `pgprot`.
- Important symbols/config: global `ioremap_prot_hook`, `arm64_ioremap_prot_hook_register()`, `__ioremap_prot()`, `early_ioremap_init()`, and `arch_memremap_can_ram_remap()`.
- Dependencies/integration: delegates actual mapping to `generic_ioremap_prot()`, relies on `pfn_is_map_memory()` from arm64 MM init, and exposes a confidential-computing style hook point before mapping device memory.
- Risks/study notes: the hook is single-registration only and failure is fatal to the mapping attempt. The RAM rejection is explicit and warns once, so any caller expecting remapped system RAM must go through `memremap`/other paths instead.
