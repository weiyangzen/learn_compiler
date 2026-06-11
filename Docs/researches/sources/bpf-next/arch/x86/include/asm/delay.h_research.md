# Research: sources/bpf-next/arch/x86/include/asm/delay.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/delay.h`
- Purpose: x86 delay calibration/backend selection declarations.
- Important symbols: `use_tsc_delay()`, `use_tpause_delay()`, `use_mwaitx_delay()`.
- Dependencies/integration: hooks into generic delay-loop infrastructure.
- Risks/study notes: declaration-only.
