# Research: sources/bpf-next/arch/microblaze/include/asm/page.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/page.h`
Purpose: core page/address translation definitions for MMU MicroBlaze. It defines `LOAD_OFFSET`, `PAGE_OFFSET`, `pte_t/pgd_t/pgprot_t`, physical/virtual conversion macros `__pa/__va`, PFN helpers, memory globals, and ties kernel virtual mapping to `CONFIG_KERNEL_START`/`CONFIG_KERNEL_BASE_ADDR`. Risk/study note: many later headers assume these address formulas exactly, so advanced Kconfig layout changes propagate here.
