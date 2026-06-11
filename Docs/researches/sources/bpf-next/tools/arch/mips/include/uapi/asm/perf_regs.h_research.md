# Research: sources/bpf-next/tools/arch/mips/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for MIPS.
- Important symbols and deps: `enum perf_event_mips_regs` for `PC` and `R1`..`R31`, with `PERF_REG_MIPS_MAX`.
- Integration/risk/study notes: straight ABI enum; no helper macros beyond the max marker.
