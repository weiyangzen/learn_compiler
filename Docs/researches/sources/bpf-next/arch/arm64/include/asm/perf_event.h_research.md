# Research: sources/bpf-next/arch/arm64/include/asm/perf_event.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/perf_event.h`
- Purpose: arm64 perf helper definitions.
- Key symbols/config: `perf_arch_bpf_user_pt_regs(regs)` exposes `user_regs`, and `perf_arch_fetch_caller_regs()` seeds a pt_regs-like snapshot with PC, FP, SP, and `PSR_MODE_EL1h`.
- Integration/risk/study: tiny interface layer between perf/BPF and arm64 register format.
