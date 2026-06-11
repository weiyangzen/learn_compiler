# Research: sources/bpf-next/arch/parisc/include/asm/traps.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/traps.h`
Purpose: trap/fault interface declarations.

Important symbols/configuration:
- `PARISC_ITLB_TRAP` fixed at 6.
- Declares fatal helpers (`parisc_terminate`, `die_if_kernel`) and page-fault helpers (`parisc_acctyp`, `trap_name`, `do_page_fault`, `handle_nadtlb_fault`).

Dependencies/integration:
- Shared between assembly entry paths and C trap/fault handlers.

Risks/study notes:
- Trap code numbers are architecture-defined; comments explicitly forbid changing ITLB trap value.
