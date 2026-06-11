# Research: sources/bpf-next/arch/powerpc/include/asm/hw_breakpoint.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hw_breakpoint.h`
- Purpose: PowerPC Book3S hardware watchpoint/breakpoint definitions and PMU integration.
- Important symbols: `struct arch_hw_breakpoint`, type bits `HW_BRK_TYPE_*`, granularity constants `HW_BREAKPOINT_SIZE`, `DABR_MAX_LEN`, `DAWR_MAX_LEN`, `nr_wp_slots()`, helpers `wp_check_constraints()` / `wp_get_instr_detail()`, PMU ops declarations, `dawr_enabled()`, `set_dawr()`.
- Dependencies/integration: depends on CPU feature detection, debug/breakpoint SPR support, perf event infrastructure, and optional `CONFIG_PPC_DAWR`.
- Risks/study notes: type bits intentionally mirror DABR/DABRX low bits. Slot count depends on `CPU_FTR_DAWR1`, so multi-watchpoint behavior is CPU-specific.
