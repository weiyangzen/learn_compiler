# Research: sources/bpf-next/arch/arm/include/asm/perf_event.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/perf_event.h`
Purpose: helper to synthesize caller register state for perf sampling. Key symbols/config: `perf_arch_fetch_caller_regs()` fills PC, frame pointer, SP, CPSR. Dependencies/integration: used by perf on ARM when capturing kernel caller context. Risks/study notes: CPSR is hard-coded to `SVC_MODE`, so it is a constructed kernel-mode frame, not raw hardware state.
