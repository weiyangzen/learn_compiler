# Research: sources/bpf-next/tools/arch/csky/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/csky/include/uapi/asm/perf_regs.h`
- Purpose: perf register index enumeration for C-SKY.
- Important symbols and deps: `enum perf_event_csky_regs`, with ABI-dependent extra registers behind `__CSKYABIV2__`.
- Integration/risk/study notes: register numbering changes with ABI variant, so producers/consumers must compile against matching ABI settings.
