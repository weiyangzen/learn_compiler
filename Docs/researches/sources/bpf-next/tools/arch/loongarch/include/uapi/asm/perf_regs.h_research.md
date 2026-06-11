# Research: sources/bpf-next/tools/arch/loongarch/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/loongarch/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for LoongArch.
- Important symbols and deps: `enum perf_event_loongarch_regs` for `PC` and `R1`..`R31`.
- Integration/risk/study notes: intentionally skips `R0` as an exposed perf register, reflecting architecture-specific ABI expectations.
