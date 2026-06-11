# Research: sources/bpf-next/tools/arch/powerpc/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for powerpc, including PMU-related extended registers.
- Important symbols and deps: `enum perf_event_powerpc_regs`, `PERF_REG_PMU_MASK`, and architecture-generation-specific extended masks `PERF_REG_PMU_MASK_300` and `_31`.
- Integration/risk/study notes: there are two maxima: `PERF_REG_POWERPC_MAX` and `PERF_REG_EXTENDED_MAX`. Consumers need to handle both baseline interrupt-frame regs and optional PMU SPR capture.
