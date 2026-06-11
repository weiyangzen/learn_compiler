# Research: sources/bpf-next/arch/arm/mach-omap2/am33xx.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/am33xx.h`
Purpose: basic AM33xx/AM43xx address constants. Important symbols: `L4_SLOW_AM33XX_BASE`, `AM33XX_SCM_BASE`, `AM33XX_CTRL_BASE`, `AM33XX_PRCM_BASE`, `AM43XX_PRCM_BASE`, `AM33XX_TAP_BASE`. Dependencies/integration: shared by low-level AM33xx code needing base addresses. Risks/study notes: tiny hardware map header; correctness is foundational for all later register definitions.
