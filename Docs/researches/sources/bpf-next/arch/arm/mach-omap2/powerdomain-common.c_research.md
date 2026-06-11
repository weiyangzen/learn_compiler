# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomain-common.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomain-common.c`
Purpose: small helper layer mapping abstract memory-bank indices to common OMAP3/4 PRM bit masks. Important symbols are `omap2_pwrdm_get_mem_bank_onstate_mask()`, `omap2_pwrdm_get_mem_bank_retst_mask()`, and `omap2_pwrdm_get_mem_bank_stst_mask()`, each switching over bank 0..4. Dependencies are PRM bit definitions for 34xx/44xx. Risk/study note: out-of-range input triggers `WARN_ON(1)` and returns `-EEXIST` in a `u32`, so callers should treat invalid-bank input as a logic bug.
