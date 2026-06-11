# Research: sources/bpf-next/arch/mips/mm/pgtable.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/pgtable.c`
- Purpose: common PGD allocation path for new address spaces.
- Important symbols/config: `pgd_alloc()` allocates via `__pgd_alloc(mm, PGD_TABLE_ORDER)`, clears user half with `pgd_init()`, then copies kernel half from `init_mm` using `memcpy`.
- Dependencies/integration: integrates process MM setup with the boot kernel page directory; exports `pgd_alloc` for wider MM use.
- Risks/study notes: kernel mappings are inherited wholesale from `init_mm`, so correctness depends on the kernel/user split at `USER_PTRS_PER_PGD` matching the architecture layout.
